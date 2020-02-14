# Procedure mapping suggestion

## Principles

1. 가급적 1:1 mapping을 우선으로 한다.

- 현존하는 standard concept 중 2 개 이상의 concept을 이용해야 한다면, 다른 정보 (person / drug 등)에서 쉽게 유추할 수 있는 정보를 무시한다.

### Case

* Case 1. (2020.02.14)

EDI code | Concept name | Concept synonym
|---|---|---|
A1100 | Medical care profound count 3-6, doctor 2· nursing 5 grade | 의료최고도 count 3-6, 의사2·간호5등

Concept ID 1 | Concept name 1| vs | Concept ID 2 | Concept name 2|
|---|---|---|---|---|
4154551	|Activities of daily living management | vs |4126495|	Activities of daily living assessment

>  수가로 청구를 받는 이유에 가급적 맞춰서 매핑 
이 경우 assessment를 진행 후 management 하는 과정에 대한 청구인데, 청구를 받는 이유는 해당 ADL level에 대한 관리 때문이므로 1번으로 mapping

## Case 2. (2020.02.14)
EDI code | Concept name | Concept synonym
|---|---|---|
AC301 | Pediatric sedation management fee- Senior General Hospital | 소아 진정관리료-상급종합병원

> Pediatric sedation management를 ATHENA에서 찾을 수 없음
이럴 경우, 1. 상급 종합병원 등 종별에 대한 정보에 대한 매칭을 하지 않고 2. 이후에도 찾을 수 없다면 환자 나이에 해당되는 정보를 무시하기로 함 (나이에 대한 정보는 환자 나이를 통해서 추정 가능)
결과적으로 4219502 (Sedation)으로 매핑

## Case 3. (2020.02.14)
EDI code | Concept name | Concept synonym
|---|---|---|
AZ202 | Cancer patient Education, consultation fee- after surgery- General hospital | 암환자 교육·상담료-수술 후_종합병원

> 4055248(Postoperative procedure education)에 매핑하기로 함. 해당 수가는 수술 후 상담을 위한 것이며, 암 수술이란 정보는 환자의 진단명 또는 수술 기록을 통해 유추할 수 있기 때문에, cancer education대신 postoperative education으로 매핑하기로 함. 
