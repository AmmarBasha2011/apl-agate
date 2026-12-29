Last updated: 2026-12-02

# مكتبة agate للغة APL

تحليل بيانات للصحفيين. كلمات عربية للغة APL تلف حزمة Python الحقيقية `agate`.

## التثبيت

```
عمار مكتبة تحميل agate
```

أو من داخل مشروعك:

```apl
استورد agate
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `agate`، فلازم تكون متسطبة:

```
pip install agate
```

## الكلمات اللي بتضيفها

**276 عنصراً عربياً** (الدوال: 272، الثوابت: 4).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `أغيت_إعداد_جلب_خيار` | `agate.config.get_option` | دالة |
| `أغيت_إعداد_ضبط_خيار` | `agate.config.set_option` | دالة |
| `أغيت_إعداد_ضبط_خيارات` | `agate.config.set_options` | دالة |
| `أغيت_اجريجاتيونس_أدنى_أدنى` | `agate.aggregations.min.Min` | دالة |
| `أغيت_اجريجاتيونس_أدنى_أدنى_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.min.Min.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_أدنى_أدنى_شغّل` | `agate.aggregations.min.Min.run` | دالة |
| `أغيت_اجريجاتيونس_أدنى_أدنى_فاليدات` | `agate.aggregations.min.Min.validate` | دالة |
| `أغيت_اجريجاتيونس_أساس_اجريجاتيون` | `agate.aggregations.base.Aggregation` | دالة |
| `أغيت_اجريجاتيونس_أساس_اجريجاتيون_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.base.Aggregation.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_أساس_اجريجاتيون_شغّل` | `agate.aggregations.base.Aggregation.run` | دالة |
| `أغيت_اجريجاتيونس_أساس_اجريجاتيون_فاليدات` | `agate.aggregations.base.Aggregation.validate` | دالة |
| `أغيت_اجريجاتيونس_أقصى_أقصى` | `agate.aggregations.max.Max` | دالة |
| `أغيت_اجريجاتيونس_أقصى_أقصى_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.max.Max.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_أقصى_أقصى_شغّل` | `agate.aggregations.max.Max.run` | دالة |
| `أغيت_اجريجاتيونس_أقصى_أقصى_فاليدات` | `agate.aggregations.max.Max.validate` | دالة |
| `أغيت_اجريجاتيونس_أقصى_بريسيسيون_أقصى_بريسيسيون` | `agate.aggregations.max_precision.MaxPrecision` | دالة |
| `أغيت_اجريجاتيونس_أقصى_بريسيسيون_أقصى_بريسيسيون_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.max_precision.MaxPrecision.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_أقصى_بريسيسيون_أقصى_بريسيسيون_شغّل` | `agate.aggregations.max_precision.MaxPrecision.run` | دالة |
| `أغيت_اجريجاتيونس_أقصى_بريسيسيون_أقصى_بريسيسيون_فاليدات` | `agate.aggregations.max_precision.MaxPrecision.validate` | دالة |
| `أغيت_اجريجاتيونس_أقصى_طول_أقصى_طول` | `agate.aggregations.max_length.MaxLength` | دالة |
| `أغيت_اجريجاتيونس_أقصى_طول_أقصى_طول_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.max_length.MaxLength.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_أقصى_طول_أقصى_طول_شغّل` | `agate.aggregations.max_length.MaxLength.run` | دالة |
| `أغيت_اجريجاتيونس_أقصى_طول_أقصى_طول_فاليدات` | `agate.aggregations.max_length.MaxLength.validate` | دالة |
| `أغيت_اجريجاتيونس_أول_أول` | `agate.aggregations.first.First` | دالة |
| `أغيت_اجريجاتيونس_أول_أول_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.first.First.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_أول_أول_شغّل` | `agate.aggregations.first.First.run` | دالة |
| `أغيت_اجريجاتيونس_أول_أول_فاليدات` | `agate.aggregations.first.First.validate` | دالة |
| `أغيت_اجريجاتيونس_أي_أي` | `agate.aggregations.any.Any` | دالة |
| `أغيت_اجريجاتيونس_أي_أي_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.any.Any.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_أي_أي_شغّل` | `agate.aggregations.any.Any.run` | دالة |
| `أغيت_اجريجاتيونس_أي_أي_فاليدات` | `agate.aggregations.any.Any.validate` | دالة |
| `أغيت_اجريجاتيونس_بيرسينتيليس_بيرسينتيليس` | `agate.aggregations.percentiles.Percentiles` | دالة |
| `أغيت_اجريجاتيونس_بيرسينتيليس_بيرسينتيليس_شغّل` | `agate.aggregations.percentiles.Percentiles.run` | دالة |
| `أغيت_اجريجاتيونس_بيرسينتيليس_بيرسينتيليس_فاليدات` | `agate.aggregations.percentiles.Percentiles.validate` | دالة |
| `أغيت_اجريجاتيونس_ديسيليس_ديسيليس` | `agate.aggregations.deciles.Deciles` | دالة |
| `أغيت_اجريجاتيونس_ديسيليس_ديسيليس_شغّل` | `agate.aggregations.deciles.Deciles.run` | دالة |
| `أغيت_اجريجاتيونس_ديسيليس_ديسيليس_فاليدات` | `agate.aggregations.deciles.Deciles.validate` | دالة |
| `أغيت_اجريجاتيونس_ستديف_بوبولاتيون_ست_ديف` | `agate.aggregations.stdev.PopulationStDev` | دالة |
| `أغيت_اجريجاتيونس_ستديف_بوبولاتيون_ست_ديف_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.stdev.PopulationStDev.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_ستديف_بوبولاتيون_ست_ديف_شغّل` | `agate.aggregations.stdev.PopulationStDev.run` | دالة |
| `أغيت_اجريجاتيونس_ستديف_بوبولاتيون_ست_ديف_فاليدات` | `agate.aggregations.stdev.PopulationStDev.validate` | دالة |
| `أغيت_اجريجاتيونس_ستديف_ست_ديف` | `agate.aggregations.stdev.StDev` | دالة |
| `أغيت_اجريجاتيونس_ستديف_ست_ديف_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.stdev.StDev.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_ستديف_ست_ديف_شغّل` | `agate.aggregations.stdev.StDev.run` | دالة |
| `أغيت_اجريجاتيونس_ستديف_ست_ديف_فاليدات` | `agate.aggregations.stdev.StDev.validate` | دالة |
| `أغيت_اجريجاتيونس_سوماري_سوماري` | `agate.aggregations.summary.Summary` | دالة |
| `أغيت_اجريجاتيونس_سوماري_سوماري_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.summary.Summary.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_سوماري_سوماري_شغّل` | `agate.aggregations.summary.Summary.run` | دالة |
| `أغيت_اجريجاتيونس_عدد_عدد` | `agate.aggregations.count.Count` | دالة |
| `أغيت_اجريجاتيونس_عدد_عدد_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.count.Count.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_عدد_عدد_شغّل` | `agate.aggregations.count.Count.run` | دالة |
| `أغيت_اجريجاتيونس_فاريانك_بوبولاتيون_فاريانك` | `agate.aggregations.variance.PopulationVariance` | دالة |
| `أغيت_اجريجاتيونس_فاريانك_بوبولاتيون_فاريانك_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.variance.PopulationVariance.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_فاريانك_بوبولاتيون_فاريانك_شغّل` | `agate.aggregations.variance.PopulationVariance.run` | دالة |
| `أغيت_اجريجاتيونس_فاريانك_بوبولاتيون_فاريانك_فاليدات` | `agate.aggregations.variance.PopulationVariance.validate` | دالة |
| `أغيت_اجريجاتيونس_فاريانك_فاريانك` | `agate.aggregations.variance.Variance` | دالة |
| `أغيت_اجريجاتيونس_فاريانك_فاريانك_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.variance.Variance.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_فاريانك_فاريانك_شغّل` | `agate.aggregations.variance.Variance.run` | دالة |
| `أغيت_اجريجاتيونس_فاريانك_فاريانك_فاليدات` | `agate.aggregations.variance.Variance.validate` | دالة |
| `أغيت_اجريجاتيونس_كل_كل` | `agate.aggregations.all.All` | دالة |
| `أغيت_اجريجاتيونس_كل_كل_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.all.All.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_كل_كل_شغّل` | `agate.aggregations.all.All.run` | دالة |
| `أغيت_اجريجاتيونس_كل_كل_فاليدات` | `agate.aggregations.all.All.validate` | دالة |
| `أغيت_اجريجاتيونس_كوارتيليس_كوارتيليس` | `agate.aggregations.quartiles.Quartiles` | دالة |
| `أغيت_اجريجاتيونس_كوارتيليس_كوارتيليس_شغّل` | `agate.aggregations.quartiles.Quartiles.run` | دالة |
| `أغيت_اجريجاتيونس_كوارتيليس_كوارتيليس_فاليدات` | `agate.aggregations.quartiles.Quartiles.validate` | دالة |
| `أغيت_اجريجاتيونس_كوينتيليس_كوينتيليس` | `agate.aggregations.quintiles.Quintiles` | دالة |
| `أغيت_اجريجاتيونس_كوينتيليس_كوينتيليس_شغّل` | `agate.aggregations.quintiles.Quintiles.run` | دالة |
| `أغيت_اجريجاتيونس_كوينتيليس_كوينتيليس_فاليدات` | `agate.aggregations.quintiles.Quintiles.validate` | دالة |
| `أغيت_اجريجاتيونس_ماد_MAD` | `agate.aggregations.mad.MAD` | دالة |
| `أغيت_اجريجاتيونس_ماد_MAD_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.mad.MAD.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_ماد_MAD_شغّل` | `agate.aggregations.mad.MAD.run` | دالة |
| `أغيت_اجريجاتيونس_ماد_MAD_فاليدات` | `agate.aggregations.mad.MAD.validate` | دالة |
| `أغيت_اجريجاتيونس_متوسط_متوسط` | `agate.aggregations.mean.Mean` | دالة |
| `أغيت_اجريجاتيونس_متوسط_متوسط_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.mean.Mean.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_متوسط_متوسط_شغّل` | `agate.aggregations.mean.Mean.run` | دالة |
| `أغيت_اجريجاتيونس_متوسط_متوسط_فاليدات` | `agate.aggregations.mean.Mean.validate` | دالة |
| `أغيت_اجريجاتيونس_مجموع_مجموع` | `agate.aggregations.sum.Sum` | دالة |
| `أغيت_اجريجاتيونس_مجموع_مجموع_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.sum.Sum.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_مجموع_مجموع_شغّل` | `agate.aggregations.sum.Sum.run` | دالة |
| `أغيت_اجريجاتيونس_مجموع_مجموع_فاليدات` | `agate.aggregations.sum.Sum.validate` | دالة |
| `أغيت_اجريجاتيونس_نمط_نمط` | `agate.aggregations.mode.Mode` | دالة |
| `أغيت_اجريجاتيونس_نمط_نمط_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.mode.Mode.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_نمط_نمط_شغّل` | `agate.aggregations.mode.Mode.run` | دالة |
| `أغيت_اجريجاتيونس_نمط_نمط_فاليدات` | `agate.aggregations.mode.Mode.validate` | دالة |
| `أغيت_اجريجاتيونس_وسيط_وسيط` | `agate.aggregations.median.Median` | دالة |
| `أغيت_اجريجاتيونس_وسيط_وسيط_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.median.Median.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_وسيط_وسيط_شغّل` | `agate.aggregations.median.Median.run` | دالة |
| `أغيت_اجريجاتيونس_وسيط_وسيط_فاليدات` | `agate.aggregations.median.Median.validate` | دالة |
| `أغيت_اجريجاتيونس_يقر_IQR` | `agate.aggregations.iqr.IQR` | دالة |
| `أغيت_اجريجاتيونس_يقر_IQR_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.iqr.IQR.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_يقر_IQR_شغّل` | `agate.aggregations.iqr.IQR.run` | دالة |
| `أغيت_اجريجاتيونس_يقر_IQR_فاليدات` | `agate.aggregations.iqr.IQR.validate` | دالة |
| `أغيت_اجريجاتيونس_يملك_نولس_يملك_نولس` | `agate.aggregations.has_nulls.HasNulls` | دالة |
| `أغيت_اجريجاتيونس_يملك_نولس_يملك_نولس_جلب_اجريجات_بيانات_نوع` | `agate.aggregations.has_nulls.HasNulls.get_aggregate_data_type` | دالة |
| `أغيت_اجريجاتيونس_يملك_نولس_يملك_نولس_شغّل` | `agate.aggregations.has_nulls.HasNulls.run` | دالة |
| `أغيت_بيانات_أنواع_أساس_بيانات_نوع` | `agate.data_types.base.DataType` | دالة |
| `أغيت_بيانات_أنواع_أساس_بيانات_نوع_تيست` | `agate.data_types.base.DataType.test` | دالة |
| `أغيت_بيانات_أنواع_أساس_بيانات_نوع_جسونيفي` | `agate.data_types.base.DataType.jsonify` | دالة |
| `أغيت_بيانات_أنواع_أساس_بيانات_نوع_كاست` | `agate.data_types.base.DataType.cast` | دالة |
| `أغيت_بيانات_أنواع_أساس_بيانات_نوع_كسفيفي` | `agate.data_types.base.DataType.csvify` | دالة |
| `أغيت_بيانات_أنواع_بولين_بولين` | `agate.data_types.boolean.Boolean` | دالة |
| `أغيت_بيانات_أنواع_بولين_بولين_جسونيفي` | `agate.data_types.boolean.Boolean.jsonify` | دالة |
| `أغيت_بيانات_أنواع_بولين_بولين_كاست` | `agate.data_types.boolean.Boolean.cast` | دالة |
| `أغيت_بيانات_أنواع_تاريخ_تاريخ` | `agate.data_types.date.Date` | دالة |
| `أغيت_بيانات_أنواع_تاريخ_تاريخ_جسونيفي` | `agate.data_types.date.Date.jsonify` | دالة |
| `أغيت_بيانات_أنواع_تاريخ_تاريخ_كاست` | `agate.data_types.date.Date.cast` | دالة |
| `أغيت_بيانات_أنواع_تاريخ_تاريخ_كسفيفي` | `agate.data_types.date.Date.csvify` | دالة |
| `أغيت_بيانات_أنواع_تاريخ_وقت_تاريخ_وقت` | `agate.data_types.date_time.DateTime` | دالة |
| `أغيت_بيانات_أنواع_تاريخ_وقت_تاريخ_وقت_جسونيفي` | `agate.data_types.date_time.DateTime.jsonify` | دالة |
| `أغيت_بيانات_أنواع_تاريخ_وقت_تاريخ_وقت_كاست` | `agate.data_types.date_time.DateTime.cast` | دالة |
| `أغيت_بيانات_أنواع_تاريخ_وقت_تاريخ_وقت_كسفيفي` | `agate.data_types.date_time.DateTime.csvify` | دالة |
| `أغيت_بيانات_أنواع_رقم_رقم` | `agate.data_types.number.Number` | دالة |
| `أغيت_بيانات_أنواع_رقم_رقم_جسونيفي` | `agate.data_types.number.Number.jsonify` | دالة |
| `أغيت_بيانات_أنواع_رقم_رقم_كاست` | `agate.data_types.number.Number.cast` | دالة |
| `أغيت_بيانات_أنواع_رقم_رقم_كسفيفي` | `agate.data_types.number.Number.csvify` | دالة |
| `أغيت_بيانات_أنواع_نص_نص` | `agate.data_types.text.Text` | دالة |
| `أغيت_بيانات_أنواع_نص_نص_كاست` | `agate.data_types.text.Text.cast` | دالة |
| `أغيت_بيانات_أنواع_وقت_فرق_وقت_فرق` | `agate.data_types.time_delta.TimeDelta` | دالة |
| `أغيت_بيانات_أنواع_وقت_فرق_وقت_فرق_كاست` | `agate.data_types.time_delta.TimeDelta.cast` | دالة |
| `أغيت_تابل_تابل` | `agate.table.Table` | دالة |
| `أغيت_تابل_تابل_إلى_جسون` | `agate.table.Table.to_json` | دالة |
| `أغيت_تابل_تابل_إلى_كسف` | `agate.table.Table.to_csv` | دالة |
| `أغيت_تابل_تابل_اجريجات` | `agate.table.Table.aggregate` | دالة |
| `أغيت_تابل_تابل_اربط` | `agate.table.Table.join` | دالة |
| `أغيت_تابل_تابل_استثناء` | `agate.table.Table.exclude` | دالة |
| `أغيت_تابل_تابل_بار_تشارت` | `agate.table.Table.bar_chart` | دالة |
| `أغيت_تابل_تابل_برينت_بارس` | `agate.table.Table.print_bars` | دالة |
| `أغيت_تابل_تابل_برينت_تابل` | `agate.table.Table.print_table` | دالة |
| `أغيت_تابل_تابل_برينت_جسون` | `agate.table.Table.print_json` | دالة |
| `أغيت_تابل_تابل_برينت_ستروكتور` | `agate.table.Table.print_structure` | دالة |
| `أغيت_تابل_تابل_برينت_كسف` | `agate.table.Table.print_csv` | دالة |
| `أغيت_تابل_تابل_برينت_هتمل` | `agate.table.Table.print_html` | دالة |
| `أغيت_تابل_تابل_بيفوت` | `agate.table.Table.pivot` | دالة |
| `أغيت_تابل_تابل_بينس` | `agate.table.Table.bins` | دالة |
| `أغيت_تابل_تابل_جد` | `agate.table.Table.find` | دالة |
| `أغيت_تابل_تابل_جمّع_حسب` | `agate.table.Table.group_by` | دالة |
| `أغيت_تابل_تابل_حد` | `agate.table.Table.limit` | دالة |
| `أغيت_تابل_تابل_دينورماليز` | `agate.table.Table.denormalize` | دالة |
| `أغيت_تابل_تابل_رينام` | `agate.table.Table.rename` | دالة |
| `أغيت_تابل_تابل_سطر_تشارت` | `agate.table.Table.line_chart` | دالة |
| `أغيت_تابل_تابل_سكاتيربلوت` | `agate.table.Table.scatterplot` | دالة |
| `أغيت_تابل_تابل_سيليكت` | `agate.table.Table.select` | دالة |
| `أغيت_تابل_تابل_فروم_ثابت` | `agate.table.Table.from_fixed` | دالة |
| `أغيت_تابل_تابل_فروم_جسون` | `agate.table.Table.from_json` | دالة |
| `أغيت_تابل_تابل_فروم_كسف` | `agate.table.Table.from_csv` | دالة |
| `أغيت_تابل_تابل_فروم_وبجيكت` | `agate.table.Table.from_object` | دالة |
| `أغيت_تابل_تابل_كولومن_تشارت` | `agate.table.Table.column_chart` | دالة |
| `أغيت_تابل_تابل_كومبوت` | `agate.table.Table.compute` | دالة |
| `أغيت_تابل_تابل_مميز` | `agate.table.Table.distinct` | دالة |
| `أغيت_تابل_تابل_ميرج` | `agate.table.Table.merge` | دالة |
| `أغيت_تابل_تابل_نورماليز` | `agate.table.Table.normalize` | دالة |
| `أغيت_تابل_تابل_هوموجينيز` | `agate.table.Table.homogenize` | دالة |
| `أغيت_تابل_تابل_وردير_حسب` | `agate.table.Table.order_by` | دالة |
| `أغيت_تابل_تابل_وهير` | `agate.table.Table.where` | دالة |
| `أغيت_تابليسيت_تابل_ضبط` | `agate.tableset.TableSet` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_إلى_جسون` | `agate.tableset.TableSet.to_json` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_إلى_كسف` | `agate.tableset.TableSet.to_csv` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_اجريجات` | `agate.tableset.TableSet.aggregate` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_اربط` | `agate.tableset.TableSet.join` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_استثناء` | `agate.tableset.TableSet.exclude` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_بار_تشارت` | `agate.tableset.TableSet.bar_chart` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_برينت_ستروكتور` | `agate.tableset.TableSet.print_structure` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_بيفوت` | `agate.tableset.TableSet.pivot` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_بينس` | `agate.tableset.TableSet.bins` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_جد` | `agate.tableset.TableSet.find` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_جمّع_حسب` | `agate.tableset.TableSet.group_by` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_حد` | `agate.tableset.TableSet.limit` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_دينورماليز` | `agate.tableset.TableSet.denormalize` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_سطر_تشارت` | `agate.tableset.TableSet.line_chart` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_سكاتيربلوت` | `agate.tableset.TableSet.scatterplot` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_سيليكت` | `agate.tableset.TableSet.select` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_فروم_جسون` | `agate.tableset.TableSet.from_json` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_فروم_كسف` | `agate.tableset.TableSet.from_csv` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_كولومن_تشارت` | `agate.tableset.TableSet.column_chart` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_كومبوت` | `agate.tableset.TableSet.compute` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_مميز` | `agate.tableset.TableSet.distinct` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_ميرج` | `agate.tableset.TableSet.merge` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_نورماليز` | `agate.tableset.TableSet.normalize` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_هافينج` | `agate.tableset.TableSet.having` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_هوموجينيز` | `agate.tableset.TableSet.homogenize` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_وردير_حسب` | `agate.tableset.TableSet.order_by` | دالة |
| `أغيت_تابليسيت_تابل_ضبط_وهير` | `agate.tableset.TableSet.where` | دالة |
| `أغيت_تيستكاس_اجات_تيست_كاس` | `agate.testcase.AgateTestCase` | دالة |
| `أغيت_تيستكاس_اجات_تيست_كاس_اسيرت_رو_ناميس` | `agate.testcase.AgateTestCase.assertRowNames` | دالة |
| `أغيت_تيستكاس_اجات_تيست_كاس_اسيرت_روس` | `agate.testcase.AgateTestCase.assertRows` | دالة |
| `أغيت_تيستكاس_اجات_تيست_كاس_اسيرت_كولومن_أنواع` | `agate.testcase.AgateTestCase.assertColumnTypes` | دالة |
| `أغيت_تيستكاس_اجات_تيست_كاس_اسيرت_كولومن_ناميس` | `agate.testcase.AgateTestCase.assertColumnNames` | دالة |
| `أغيت_ثابت_ريدير` | `agate.fixed.Reader` | دالة |
| `أغيت_ثابت_ريدير_2` | `agate.fixed.reader` | دالة |
| `أغيت_ثابت_فيلد` | `agate.fixed.Field` | دالة |
| `أغيت_ثابت_قاموس_ريدير` | `agate.fixed.DictReader` | دالة |
| `أغيت_روس_رو` | `agate.rows.Row` | دالة |
| `أغيت_كسف_بي_3_ريدير` | `agate.csv_py3.Reader` | دالة |
| `أغيت_كسف_بي_3_ريدير_2` | `agate.csv_py3.reader` | دالة |
| `أغيت_كسف_بي_3_سنيفير` | `agate.csv_py3.Sniffer` | دالة |
| `أغيت_كسف_بي_3_سنيفير_سنيف` | `agate.csv_py3.Sniffer.sniff` | دالة |
| `أغيت_كسف_بي_3_قاموس_ريدير` | `agate.csv_py3.DictReader` | دالة |
| `أغيت_كسف_بي_3_قاموس_وريتير` | `agate.csv_py3.DictWriter` | دالة |
| `أغيت_كسف_بي_3_قاموس_وريتير_وريتيرو` | `agate.csv_py3.DictWriter.writerow` | دالة |
| `أغيت_كسف_بي_3_قاموس_وريتير_وريتيروس` | `agate.csv_py3.DictWriter.writerows` | دالة |
| `أغيت_كسف_بي_3_وريتير` | `agate.csv_py3.Writer` | دالة |
| `أغيت_كسف_بي_3_وريتير_2` | `agate.csv_py3.writer` | دالة |
| `أغيت_كسف_بي_3_وريتير_وريتيرو` | `agate.csv_py3.Writer.writerow` | دالة |
| `أغيت_كسف_بي_3_وريتير_وريتيروس` | `agate.csv_py3.Writer.writerows` | دالة |
| `أغيت_كولومنس_كولومن` | `agate.columns.Column` | دالة |
| `أغيت_كولومنس_كولومن_قيم` | `agate.columns.Column.values` | دالة |
| `أغيت_كولومنس_كولومن_قيم_مرتب` | `agate.columns.Column.values_sorted` | دالة |
| `أغيت_كولومنس_كولومن_قيم_مميز` | `agate.columns.Column.values_distinct` | دالة |
| `أغيت_كولومنس_كولومن_قيم_ويثاوت_نولس` | `agate.columns.Column.values_without_nulls` | دالة |
| `أغيت_كولومنس_كولومن_قيم_ويثاوت_نولس_مرتب` | `agate.columns.Column.values_without_nulls_sorted` | دالة |
| `أغيت_كولومنس_نول_هاندلير` | `agate.columns.null_handler` | دالة |
| `أغيت_كومبوتاتيونس_أساس_كومبوتاتيون` | `agate.computations.base.Computation` | دالة |
| `أغيت_كومبوتاتيونس_أساس_كومبوتاتيون_جلب_كومبوتيد_بيانات_نوع` | `agate.computations.base.Computation.get_computed_data_type` | دالة |
| `أغيت_كومبوتاتيونس_أساس_كومبوتاتيون_شغّل` | `agate.computations.base.Computation.run` | دالة |
| `أغيت_كومبوتاتيونس_أساس_كومبوتاتيون_فاليدات` | `agate.computations.base.Computation.validate` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينت_بيرسينت` | `agate.computations.percent.Percent` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينت_بيرسينت_جلب_كومبوتيد_بيانات_نوع` | `agate.computations.percent.Percent.get_computed_data_type` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينت_بيرسينت_شغّل` | `agate.computations.percent.Percent.run` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينت_بيرسينت_فاليدات` | `agate.computations.percent.Percent.validate` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينت_تشانج_بيرسينت_تشانج` | `agate.computations.percent_change.PercentChange` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينت_تشانج_بيرسينت_تشانج_جلب_كومبوتيد_بيانات_نوع` | `agate.computations.percent_change.PercentChange.get_computed_data_type` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينت_تشانج_بيرسينت_تشانج_شغّل` | `agate.computations.percent_change.PercentChange.run` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينت_تشانج_بيرسينت_تشانج_فاليدات` | `agate.computations.percent_change.PercentChange.validate` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينتيل_رانك_بيرسينتيل_رانك` | `agate.computations.percentile_rank.PercentileRank` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينتيل_رانك_بيرسينتيل_رانك_شغّل` | `agate.computations.percentile_rank.PercentileRank.run` | دالة |
| `أغيت_كومبوتاتيونس_بيرسينتيل_رانك_بيرسينتيل_رانك_فاليدات` | `agate.computations.percentile_rank.PercentileRank.validate` | دالة |
| `أغيت_كومبوتاتيونس_تشانج_تشانج` | `agate.computations.change.Change` | دالة |
| `أغيت_كومبوتاتيونس_تشانج_تشانج_جلب_كومبوتيد_بيانات_نوع` | `agate.computations.change.Change.get_computed_data_type` | دالة |
| `أغيت_كومبوتاتيونس_تشانج_تشانج_شغّل` | `agate.computations.change.Change.run` | دالة |
| `أغيت_كومبوتاتيونس_تشانج_تشانج_فاليدات` | `agate.computations.change.Change.validate` | دالة |
| `أغيت_كومبوتاتيونس_رانك_رانك` | `agate.computations.rank.Rank` | دالة |
| `أغيت_كومبوتاتيونس_رانك_رانك_جلب_كومبوتيد_بيانات_نوع` | `agate.computations.rank.Rank.get_computed_data_type` | دالة |
| `أغيت_كومبوتاتيونس_رانك_رانك_شغّل` | `agate.computations.rank.Rank.run` | دالة |
| `أغيت_كومبوتاتيونس_سلوج_سلوج` | `agate.computations.slug.Slug` | دالة |
| `أغيت_كومبوتاتيونس_سلوج_سلوج_جلب_كومبوتيد_بيانات_نوع` | `agate.computations.slug.Slug.get_computed_data_type` | دالة |
| `أغيت_كومبوتاتيونس_سلوج_سلوج_شغّل` | `agate.computations.slug.Slug.run` | دالة |
| `أغيت_كومبوتاتيونس_سلوج_سلوج_فاليدات` | `agate.computations.slug.Slug.validate` | دالة |
| `أغيت_كومبوتاتيونس_فورمولا_فورمولا` | `agate.computations.formula.Formula` | دالة |
| `أغيت_كومبوتاتيونس_فورمولا_فورمولا_جلب_كومبوتيد_بيانات_نوع` | `agate.computations.formula.Formula.get_computed_data_type` | دالة |
| `أغيت_كومبوتاتيونس_فورمولا_فورمولا_شغّل` | `agate.computations.formula.Formula.run` | دالة |
| `أغيت_مابيد_تسلسل_مابيد_تسلسل` | `agate.mapped_sequence.MappedSequence` | دالة |
| `أغيت_مابيد_تسلسل_مابيد_تسلسل_جلب` | `agate.mapped_sequence.MappedSequence.get` | دالة |
| `أغيت_مابيد_تسلسل_مابيد_تسلسل_عناصر` | `agate.mapped_sequence.MappedSequence.items` | دالة |
| `أغيت_مابيد_تسلسل_مابيد_تسلسل_قاموس` | `agate.mapped_sequence.MappedSequence.dict` | دالة |
| `أغيت_مابيد_تسلسل_مابيد_تسلسل_قيم` | `agate.mapped_sequence.MappedSequence.values` | دالة |
| `أغيت_مابيد_تسلسل_مابيد_تسلسل_مفاتيح` | `agate.mapped_sequence.MappedSequence.keys` | دالة |
| `أغيت_نوع_تيستير_نوع_تيستير` | `agate.type_tester.TypeTester` | دالة |
| `أغيت_نوع_تيستير_نوع_تيستير_شغّل` | `agate.type_tester.TypeTester.run` | دالة |
| `أغيت_وارنس_دوبليكات_كولومن_وارنينج` | `agate.warns.DuplicateColumnWarning` | دالة |
| `أغيت_وارنس_نول_كالكولاتيون_وارنينج` | `agate.warns.NullCalculationWarning` | دالة |
| `أغيت_وارنس_وارن_دوبليكات_كولومن` | `agate.warns.warn_duplicate_column` | دالة |
| `أغيت_وارنس_وارن_نول_كالكولاتيون` | `agate.warns.warn_null_calculation` | دالة |
| `أغيت_وارنس_وارن_وناميد_كولومن` | `agate.warns.warn_unnamed_column` | دالة |
| `أغيت_وارنس_وناميد_كولومن_وارنينج` | `agate.warns.UnnamedColumnWarning` | دالة |
| `أغيت_وتيلس_أقصى_بريسيسيون` | `agate.utils.max_precision` | دالة |
| `أغيت_وتيلس_بارس_وبجيكت` | `agate.utils.parse_object` | دالة |
| `أغيت_وتيلس_ديدوبليكات` | `agate.utils.deduplicate` | دالة |
| `أغيت_وتيلس_راوند_ليميتس` | `agate.utils.round_limits` | دالة |
| `أغيت_وتيلس_سلوجيفي` | `agate.utils.slugify` | دالة |
| `أغيت_وتيلس_كوانتيليس` | `agate.utils.Quantiles` | دالة |
| `أغيت_وتيلس_كوانتيليس_لوكات` | `agate.utils.Quantiles.locate` | دالة |
| `أغيت_وتيلس_ليتير_اسم` | `agate.utils.letter_name` | دالة |
| `أغيت_وتيلس_ماك_رقم_فورماتير` | `agate.utils.make_number_formatter` | دالة |
| `أغيت_وتيلس_ميمويز` | `agate.utils.memoize` | دالة |
| `أغيت_وتيلس_نول_وردير` | `agate.utils.NullOrder` | دالة |
| `أغيت_وتيلس_وسيط` | `agate.utils.median` | دالة |
| `أغيت_وتيلس_يسيكوينك` | `agate.utils.issequence` | دالة |
| `أغيت_يكسيبتيونس_بيانات_نوع_خطأ` | `agate.exceptions.DataTypeError` | دالة |
| `أغيت_يكسيبتيونس_فيلد_حجم_حد_خطأ` | `agate.exceptions.FieldSizeLimitError` | دالة |
| `أغيت_يكسيبتيونس_كاست_خطأ` | `agate.exceptions.CastError` | دالة |
| `أغيت_يكسيبتيونس_ونسوبورتيد_اجريجاتيون_خطأ` | `agate.exceptions.UnsupportedAggregationError` | دالة |
| `أغيت_ROUND_FLOOR` | `agate.ROUND_FLOOR` | ثابت |
| `أغيت_ROUND_سيلينج` | `agate.ROUND_CEILING` | ثابت |
| `أغيت_وتيلس_ROUND_FLOOR` | `agate.utils.ROUND_FLOOR` | ثابت |
| `أغيت_وتيلس_ROUND_سيلينج` | `agate.utils.ROUND_CEILING` | ثابت |
