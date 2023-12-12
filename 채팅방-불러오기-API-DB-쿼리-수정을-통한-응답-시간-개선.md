### 현재 코드

```jsx
async findRoomList(userId: string) {
    const subquery = this.chatRepository 
      .createQueryBuilder('chat') // chatRepository 를 chat 이름을 가져온다
      .select('chat.id', 'id') // select 로 column 을 가져오는데 두번째 인자는 alias
      .addSelect('chat.chat_room', 'chat_room')
      .addSelect('chat.message', 'message')
      .addSelect('chat.create_date', 'create_date')
      .where( // 서브쿼리 사용 , chat.chat_room 으로 그룹지은 chat 들 중 각각에서 MAX(id) 를 가져옴
        'chat.id IN (SELECT MAX(chat.id) FROM chat GROUP BY chat.chat_room)',
      );
	// subquery 의 동작은 -> 채팅을 채팅방을 기준으로 그룹별로 묶은 후 각각에서 Max id 를 뽑은 후 
	// chat 에서 해당 subquery 의 결과에 chat.id 가 들어있으면 가져온다.
  // 각 채팅방별로 마지막 메시지와 정보들을 가져옴
    const rooms = await this.chatRoomRepository
      .createQueryBuilder('chat_room')   // 
      .leftJoin(           
        '(' + subquery.getQuery() + ')', // 서브쿼리로 만든 테이블을 chat_info 로 leftJoin
        'chat_info',
        'chat_room.id = chat_info.chat_room', // subquery 에서 가져온 채팅들을 chat_room 과 leftjoin
      )
      .leftJoin( // 이후 유저들의 정보를 가져옴
        'chat_room.writerUser', // chat_room 에서의 외래키
        'writer', // Join 하려는 table 의 alias
        'chat_room.writerUser = writer.user_hash', // 조건 
      )
      .leftJoin(
        'chat_room.userUser',
        'user',
        'chat_room.userUser = user.user_hash',
      )
      .leftJoin('chat_room.post', 'post', 'chat_room.post = post.id')
		// 여기까지 각각의 외래키들을 이용해 alias 로 table 을 join 한다.
      .select([
        'chat_room.id as room_id', // 선택할 때, 이름 변경
        'chat_room.writer as writer',
        'writer.nickname as writer_nickname',
        'writer.profile_img as writer_profile_img',
        'chat_room.user as user',
        'user.nickname as user_nickname',
        'user.profile_img as user_profile_img',
        'chat_room.post_id as post_id',
        'post.title as post_title',
        'post.thumbnail as post_thumbnail',
        'chat_info.create_date as last_chat_date',
        'chat_info.message as last_chat',
      ])
      .where('chat_room.writer = :userId', { userId: userId })
      .orWhere('chat_room.user = :userId', { userId: userId })
      .getRawMany();

    return rooms.reduce((acc, cur) => {
      cur.writer_profile_img =
        cur.writer_profile_img === null
          ? this.configService.get('DEFAULT_PROFILE_IMAGE') // DB Query IFNULL 로 수정가능
          : cur.writer_profile_img;
      cur.user_profile_img =
        cur.user_profile_img === null
          ? this.configService.get('DEFAULT_PROFILE_IMAGE')
          : cur.user_profile_img;
      acc.push(cur);
      return acc;
    }, []);
  }

## leftJoin 에는 2가지 버젼이 있음

1. property 에 해당 외래키를 작성
leftJoin(property: string, alias: string, condition?: string, parameters?: ObjectLiteral): this;

2. entity 로 주어지는 table 을 Join 한다
leftJoin(entity: Function | string, alias: string, condition?: string, parameters?: ObjectLiteral): this;

위의 쿼리에서 두가지를 모두 사용하였다 
1 은 현재 있는 entity , 2 는 서브쿼리를 이용한 table join

```

### 개선 이전 코드

```jsx
let now = new Set();
    const rooms = await this.chatRoomRepository
      .createQueryBuilder('chat_room')
      .select([
        'chat_room.user',
        'chat_room.writer',
        'chat_room.id',
        'chat_room.post_id',
        'chat.message',
        'chat.create_date',
      ])
      .where('chat_room.user = :userId', {
        userId: userId,
      })
      .orWhere('chat_room.writer = :userId', {
        userId: userId,
      })
      .leftJoin('chat', 'chat', 'chat_room.id = chat.chat_room')
      .orderBy('chat.id', 'DESC')
      .addSelect(['user.w.user_hash', 'user.w.profile_img', 'user.w.nickname'])
      .leftJoin('user', 'user.w', 'user.w.user_hash = chat_room.writer')
      .addSelect(['user.u.user_hash', 'user.u.profile_img', 'user.u.nickname'])
      .leftJoin('user', 'user.u', 'user.u.user_hash = chat_room.user')
      .addSelect(['post.thumbnail', 'post.title'])
      .leftJoin('post', 'post', 'post.id = chat_room.post_id')
      .getRawMany();

    const result = rooms
      .reduce((acc, cur) => {
        acc.push({
          room_id: cur.chat_room_id,
          post_id: cur.chat_room_post_id,
          post_title: cur.post_title,
          post_thumbnail: cur.post_thumbnail,
          user: cur['user.w_user_hash'],
          user_profile_img: cur['user.w_profile_img'],
          user_nickname: cur['user.w_nickname'],
          writer: cur['user.u_user_hash'],
          writer_profile_img: cur['user.u_profile_img'],
          writer_nickname: cur['user.u_nickname'],
          last_chat: cur.chat_message,
          last_chat_date: cur.chat_create_date,
        });
        return acc;
      }, [])
      .sort((a, b) => {
        return b.last_chat_date - a.last_chat_date;
      })
      .reduce((acc, cur) => {
        if (!now.has(cur.room_id)) {
          acc.push(cur);
          now.add(cur.room_id);
        }
        return acc;
      }, []);

    return result;
```

 

- 개선 이전 코드 POSTMAN 응답 시간
    
    Iteration 300 회 , 응답 간 지연 시간 10ms 설정
    
- 평균 응답 시간 : 51ms

![image](https://github.com/boostcampwm2023/iOS05-Village/assets/61961553/124b17ee-fd7b-41b2-a84e-6499d38c5b39)

![image](https://github.com/boostcampwm2023/iOS05-Village/assets/61961553/30b8845b-0df5-406a-a746-615efd29404e)

