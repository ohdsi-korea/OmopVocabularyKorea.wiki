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

## Case 4. (2020.02.21)
Concept ID 1 | Concept name 1| vs | Concept ID 2 | Concept name 2|
|---|---|---|---|---|
43021817 |Stroke care management | vs |44807037| Acute stroke care management

>  Sub-ICU Patient Care-Stroke unit 임을 고려하고, acute에 대한 정보는 cohort definition시에 정의 할 수 있을 것으로 생각됨.
따라서, Stroke care management로 매핑하기로 결정.


## Case 5. (2020.02.21)
Concept ID 1 | Concept name 1| vs | Concept ID 2 | Concept name 2|
|---|---|---|---|---|
4237498 |Perinatal care management | vs |44805394| Gynaecology inpatient care management

>  Gynaecology inpatient care management는 산부보다 부인과에 초점이 맞춰진 concept으로 생각되기 때문에, 산부에 초점이 더 맞춰진 Perinatal care management으로 매핑하기로 결정.


## Case 6. (2020.02.21)
Concept ID 1 | Concept name 1| vs | Concept ID 2 | Concept name 2|
|---|---|---|---|---|
4257051 |Breast feeding support management | vs |4234170| Procedure related to breastfeeding

> 신생아모유수유간호관리료라는 개념이 모호하고, Procedure related to breastfeeding 가 Breast feeding support management에 비해 보다 더 포괄적인 정보를 담고 있기 때문에 Procedure related to breastfeeding로 매핑하기로 결정.

## Case 7. (2020.02.21)
Concept ID 1 | Concept name 1| vs | Concept ID 2 | Concept name 2|
|---|---|---|---|---|
4295949 |Cardiac care management | vs |4042673|Procedure on heart

> 심장통합진료료는 관상동맥질환, 판막질환, 선천성 심장질환, 말기 심부전 등에 대한 청구이기 때문에 심장질환이 발생한 후 관리를 하는 개념인 Cardiac care management보다 내/외과적인 시술에 대해 포괄적으로 사용되는 Procedure on heart로 결정.

## Case 8. (2020.02.21)
Concept ID 1 | Concept name 1| vs | Concept ID 2 | Concept name 2|
|---|---|---|---|---|
46285817 |Provision of specialist intensive care registered nurse escort | vs |46285813|Provision of specialist intensive care medical escort
<s>
> 상급종합병원-3등급간호관리료적용 일반중환자실입원료 중에서, 상급종합병원에 대한 정보는 visit에서 확인 할 수 있음. 다만, 3등급간호관리료적용에 대한 정보를 포함하려면 registered nurse escort가 더 적합하게 보이지만, 일반중환자실입원료가 간호행위와 의료행위가 모두 포함된 것으로 생각되어 Provision of specialist intensive care medical escort로 매핑하기로 결정.
</s>
> 다음 회의시 재논의 필요
> 다음 회의 (2020.06.10) 에서 44804818 Critical care medicine care management로 결정

## Case 9. (2020.06.10)
Concept ID 1 | Concept name 1| vs | Concept ID 2 | Concept name 2|
|---|---|---|---|---|
4295046 |Home health aide service management | vs |42537943|Respite care case management
> CPT4에 포함되는 4295046 Home health aide service management로 결정

## Case 10. (2020.06.10)
Concept ID 1 | Concept name 1| vs | Concept ID 2 | Concept name 2|
|---|---|---|---|---|
4223087	|Radiation therapy treatment management | vs |4040580|	Making of shielding block for radiotherapy
> Lead-Shielded Room Patient Care	상급종합병원 납차폐특수치료실입원료