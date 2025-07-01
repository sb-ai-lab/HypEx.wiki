# Matching

**Matching** — это инструмент для корректного сравнения групп в ситуациях, когда стандартный A/B-тест невозможен. Мэтчинг позволяет устранить искажения, связанные с различиями в базовых признаках, и получить более честную оценку эффекта.

## Как работает Matching в HypEx

1. **Назначение ролей**  
   - **FeatureRole** — признаки, по которым производится подбор пар.
   - **TreatmentRole** — бинарная колонка с принадлежностью к тестовой группе.
   - **TargetRole** — целевая метрика (например, выручка).
   - **InfoRole** — вспомогательная информация (ID и т.д.).

2. **Пайплайн мэтчинга**  
   - Категориальные признаки кодируются.
   - Вычисляется расстояние между объектами (Mahalanobis или L2).
   - Для каждого объекта ищется пара из другой группы с минимальным расстоянием (поиск с помощью faiss).
   - Оцениваются эффекты: ATT, ATC, ATE.

## Основные метрики

- **ATT (Average Treatment effect on Treated)** — средний эффект для тестовых объектов.
- **ATC (Average Treatment effect on Controls)** — средний эффект для контрольных объектов.
- **ATE (Average Treatment Effect)** — средневзвешенное между ATT и ATC, общий эффект воздействия.

> В HypEx колонка `Effect Size` в отчете — это значение ATT, ATC или ATE в зависимости от выбранной метрики.

## Проверка однородности групп после мэтчинга

- **T-test** и **KS-test** для числовых признаков:
  - Проверяют, насколько сопоставимы распределения признаков в группах после мэтчинга.
  - Если `pass = OK` — однородность по признаку достигнута.
  - Если `pass = NOT OK` — возможен дисбаланс, стоит проверить качество подбора пар.
- **p-value** — вероятность случайного различия (подробнее: [p-value](https://en.wikipedia.org/wiki/P-value)). Если p-value > 0.05, однородность считается достигнутой.

## Пример кода

```python
from hypex import Matching
from hypex.dataset import Dataset, FeatureRole, InfoRole, TargetRole, TreatmentRole

data = Dataset(
    roles={
        "user_id": InfoRole(int),
        "treat": TreatmentRole(int),
        "post_spends": TargetRole(float)
    },
    data="data.csv",
    default_role=FeatureRole(),
)

data = data.fillna(method="bfill")
test = Matching(quality_tests=['t-test', 'ks-test'])
result = test.execute(data)
print(result.resume)
print(result.quality_results)
```

## Пример отчета

**Оценка эффекта:**

| Effect Size | Standard Error | P-value | CI Lower | CI Upper | outcome      |
|-------------|---------------|---------|----------|----------|--------------|
| ATT         | 63.37         | 2.45    | 0.0      | 58.57    | 68.16        | post_spends |
| ATC         | 96.47         | 1.57    | 0.0      | 93.40    | 99.55        | post_spends |
| ATE         | 80.13         | 1.44    | 0.0      | 77.31    | 82.95        | post_spends |

**Проверка однородности групп:**

| feature       | TTest pass | TTest p-value | KSTest pass | KSTest p-value |
|---------------|------------|---------------|-------------|----------------|
| signup_month  | NOT OK     | 0.00          | NOT OK      | 0.00           |
| pre_spends    | NOT OK     | 1.8e-212      | NOT OK      | 3.2e-231       |
| age           | OK         | 0.96          | OK          | 0.72           |

## Гибкость Matching в HypEx

- Можно выбирать метрику оценки (`metric="ate"`, `"att"`, `"atc"`).
- Можно менять способ вычисления расстояния (`distance="mahalanobis"` или `"l2"`).
- Можно настраивать качество подбора пар с помощью дополнительных тестов баланса.

**Matching в HypEx** — это быстрый и прозрачный способ получить честную оценку эффекта с учетом всех важных признаков, даже если группы изначально не были сопоставимы!