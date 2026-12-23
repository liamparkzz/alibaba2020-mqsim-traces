# Alibaba 2020 볼륨 38·132·228·277 (MQSim 형식)

[Alibaba Block Traces 2020](https://github.com/alibaba/block-traces)의 볼륨 1,000개 중 SWANS 실험에 사용한 **4개 볼륨만** MQSim 입력 형식으로 변환한 트레이스입니다.

## 다운로드

| 볼륨 | 구간 | 파일 | 압축 크기 | 압축 해제 후 | 요청 수 | 총 쓰기량 |
|---|---|---|---:|---:|---:|---:|
| 132 | 31일 전체 | [alibaba2020_132.zip](https://github.com/liamparkzz/alibaba2020-mqsim-traces/releases/download/v1.0/alibaba2020_132.zip) | 113 MB | 433 MB | 13,199,244 | 1,911.7 GiB |
| 228 | 31일 전체 | [alibaba2020_228.zip](https://github.com/liamparkzz/alibaba2020-mqsim-traces/releases/download/v1.0/alibaba2020_228.zip) | 691 MB | 3.31 GB | 104,498,731 | 842.2 GiB |
| 38 | 앞 5.8일 | [alibaba2020_38_5.8d.zip](https://github.com/liamparkzz/alibaba2020-mqsim-traces/releases/download/v1.1/alibaba2020_38_5.8d.zip) | 1.47 GB | 6.13 GB | 194,889,321 | 2,589.1 GiB |
| 277 | 앞 5.8일 | [alibaba2020_277_5.8d.zip](https://github.com/liamparkzz/alibaba2020-mqsim-traces/releases/download/v1.1/alibaba2020_277_5.8d.zip) | 267 MB | 1.19 GB | 37,471,310 | 759.5 GiB |

파일 무결성은 [SHA256SUMS.txt](SHA256SUMS.txt)로 확인할 수 있습니다.

### 볼륨 38·277의 구간

이 두 볼륨은 31일 전체가 아니라 원본 CSV의 앞 3,204,063,771행(약 5.8일)에 들어 있는 요청입니다. 실험에 사용한 파일 자체가 아니라, 실험 기록의 수치에 맞춰 원본에서 다시 추출한 것입니다.

- 두 볼륨의 총 쓰기량(2,589.14 / 759.50 GiB)과 SSD 4개의 쓰기 비율(16 MiB 스트라이프)이 실험 기록과 소수 둘째 자리까지 일치합니다.
- 이 수치를 만족하는 구간의 끝은 약 1.8만 행 안에 있습니다. 따라서 실제 실험 입력과의 차이는 볼륨 38에서 최대 약 700건, 볼륨 277에서 최대 몇 건으로 추정합니다.

## 형식

한 줄이 요청 하나이며, 공백으로 구분한 5개 열입니다.

```text
time_ns device start_LBA sectors type
```

| 열 | 설명 |
|---|---|
| `time_ns` | 볼륨의 첫 요청을 0으로 한 시각 (ns) |
| `device` | 항상 0 |
| `start_LBA` | 시작 주소 (512 B 섹터) |
| `sectors` | 요청 크기 (512 B 섹터) |
| `type` | 0 = 쓰기, 1 = 읽기 |

MQSim 워크로드 XML의 `File_Path`에 압축을 푼 `.trace` 파일을 지정하고, `Time_Unit`은 `NANOSECOND`로 설정하세요.

## 원본에서 바꾼 점

- 전체 CSV에서 해당 볼륨의 요청만 추출했습니다. 표에 적은 구간 안의 요청은 빠짐없이 들어 있습니다.
- 시각을 µs에서 ns로 바꾸고, 볼륨별 첫 요청이 0이 되도록 옮겼습니다.
- 주소와 크기를 바이트에서 512 B 섹터 단위로 바꿨습니다.
- 볼륨 번호 열은 `0`으로, `W`/`R`은 `0`/`1`로 바꿨습니다.

원본 CSV는 [cache-datasets 미러](https://s3.amazonaws.com/cache-datasets/cache_dataset_txt/2020_alibabaBlock/alibabaBlock2020.csv.zst)에서 받았습니다.

## 출처와 라이선스

원본 데이터는 Alibaba Group이 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)으로 공개했으며, 이 저장소의 변환본도 같은 조건으로 배포합니다. 사용할 때 원본 출처를 표시해 주세요. 이 저장소는 Alibaba Group과 관련이 없습니다.
