## 트러블 슈팅
Simulator에서 UITextField를 탭하는 경우 간헐적으로 몇초간 멈추는 현상이 발생했다.

멘토님께서 알려주신 방법중 Xcode Instruments 중에 Time Profiler를 이용하면 응답이 느린 구간을 찾을 수 있었다. 이런 응답이 지연되는 시간중 특히 긴 시간을 `Severe Hang`이라고 한다.

![image](https://github.com/boostcampwm2023/iOS05-Village/assets/128480641/1a77272a-70df-46b5-8991-26f482a0a6da)

Simulator에서 Recording한 경우 `The data volume is too high for a recoding mode of "Immediate" and some data had to be dropped to move forward` 라는 오류가 발생한다. 검색한 결과 Recording Mode를 `Deferred`로 변경하여 해결했다. 그리고 실제 기기를 Simulator로 선택하면 해당 오류는 발생하지 않는다. 

![image](https://github.com/boostcampwm2023/iOS05-Village/assets/128480641/13009dc0-cd12-4b42-a755-6dba94774082)

해당 설정을 변경해도 Severe Hang은 없어지지 않았다. 16.63초나 응답이 늦어졌다.

KeyBoard가 올라가고 내려가는 것에 애니메이션과 Constraint를 변경해주는데, 이 작업을 main 큐에서 작업을 수행하지 않았다. 그래서 main 큐로 옮겨줬다.

그리고 constraint를 isActive = false → constraint 변경 → isActive = true 로 변경하던 작업을 constarint.constant를 직접 수정하는 방법으로 변경하여 Severe Hang을 해소했다.

## 결과

Simulator

![image](https://github.com/boostcampwm2023/iOS05-Village/assets/128480641/b142372c-c930-4928-a6bb-dd707314bc05)

실제 기기를 Simulator로 선택

![image](https://github.com/boostcampwm2023/iOS05-Village/assets/128480641/a39944c5-2998-484e-83c2-28ec35c17a02)
