Last updated: 2026-12-25

# مكتبة logfire_sdk للغة APL

مكتبة logfire_sdk للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `logfire`.

## التثبيت

```
عمار مكتبة تحميل logfire_sdk
```

أو من داخل مشروعك:

```apl
استورد logfire
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `logfire`، فلازم تكون متسطبة:

```
pip install logfire-sdk
```

## الكلمات اللي بتضيفها

**272 عنصراً عربياً** (الدوال: 229، الثوابت: 43).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_أنواع_استثناء_رد_نداء_هيلبير` | `logfire.types.ExceptionCallbackHelper` | دالة |
| `مكتبة_أنواع_استثناء_رد_نداء_هيلبير_نو_ريكورد_استثناء` | `logfire.types.ExceptionCallbackHelper.no_record_exception` | دالة |
| `مكتبة_أنواع_سبان_ليفيل` | `logfire.types.SpanLevel` | دالة |
| `مكتبة_أنواع_سبان_ليفيل_فروم_سبان` | `logfire.types.SpanLevel.from_span` | دالة |
| `مكتبة_أنواع_سيرفير_ريسبونس_رد_نداء_هيلبير` | `logfire.types.ServerResponseCallbackHelper` | دالة |
| `مكتبة_أنواع_سيرفير_ريسبونس_رد_نداء_هيلبير_افتراضي_هوك` | `logfire.types.ServerResponseCallbackHelper.default_hook` | دالة |
| `مكتبة_أنواع_نص_قيمة` | `logfire.types.StringValue` | دالة |
| `مكتبة_بروباجات_اتاتش_كونتيكست` | `logfire.propagate.attach_context` | دالة |
| `مكتبة_بروباجات_جلب_كونتيكست` | `logfire.propagate.get_context` | دالة |
| `مكتبة_بروباجات_غلاف_بروباجاتور` | `logfire.propagate.WrapperPropagator` | دالة |
| `مكتبة_بروباجات_غلاف_بروباجاتور_يكستراكت` | `logfire.propagate.WrapperPropagator.extract` | دالة |
| `مكتبة_بروباجات_غلاف_بروباجاتور_ينجيكت` | `logfire.propagate.WrapperPropagator.inject` | دالة |
| `مكتبة_بروباجات_نو_يكستراكت_تراك_كونتيكست_بروباجاتور` | `logfire.propagate.NoExtractTraceContextPropagator` | دالة |
| `مكتبة_بروباجات_نو_يكستراكت_تراك_كونتيكست_بروباجاتور_يكستراكت` | `logfire.propagate.NoExtractTraceContextPropagator.extract` | دالة |
| `مكتبة_بروباجات_وارن_عند_يكستراكت_تراك_كونتيكست_بروباجاتور` | `logfire.propagate.WarnOnExtractTraceContextPropagator` | دالة |
| `مكتبة_بروباجات_وارن_عند_يكستراكت_تراك_كونتيكست_بروباجاتور_يكستراكت` | `logfire.propagate.WarnOnExtractTraceContextPropagator.extract` | دالة |
| `مكتبة_دب_ابي_بروجرامينج_خطأ` | `logfire.db_api.ProgrammingError` | دالة |
| `مكتبة_دب_ابي_خطأ` | `logfire.db_api.Error` | دالة |
| `مكتبة_دب_ابي_داتاباس_خطأ` | `logfire.db_api.DatabaseError` | دالة |
| `مكتبة_دب_ابي_كورسور` | `logfire.db_api.Cursor` | دالة |
| `مكتبة_دب_ابي_كورسور_أغلق` | `logfire.db_api.Cursor.close` | دالة |
| `مكتبة_دب_ابي_كورسور_سيتاوتبوتسيز` | `logfire.db_api.Cursor.setoutputsize` | دالة |
| `مكتبة_دب_ابي_كورسور_سيتينبوتسيزيس` | `logfire.db_api.Cursor.setinputsizes` | دالة |
| `مكتبة_دب_ابي_كورسور_فيتشال` | `logfire.db_api.Cursor.fetchall` | دالة |
| `مكتبة_دب_ابي_كورسور_فيتشماني` | `logfire.db_api.Cursor.fetchmany` | دالة |
| `مكتبة_دب_ابي_كورسور_فيتشون` | `logfire.db_api.Cursor.fetchone` | دالة |
| `مكتبة_دب_ابي_كورسور_يكسيكوت` | `logfire.db_api.Cursor.execute` | دالة |
| `مكتبة_دب_ابي_كورسور_يكسيكوتيماني` | `logfire.db_api.Cursor.executemany` | دالة |
| `مكتبة_دب_ابي_كونيكت` | `logfire.db_api.connect` | دالة |
| `مكتبة_دب_ابي_كونيكتيون` | `logfire.db_api.Connection` | دالة |
| `مكتبة_دب_ابي_كونيكتيون_أغلق` | `logfire.db_api.Connection.close` | دالة |
| `مكتبة_دب_ابي_كونيكتيون_رولباك` | `logfire.db_api.Connection.rollback` | دالة |
| `مكتبة_دب_ابي_كونيكتيون_كورسور` | `logfire.db_api.Connection.cursor` | دالة |
| `مكتبة_دب_ابي_كونيكتيون_كوميت` | `logfire.db_api.Connection.commit` | دالة |
| `مكتبة_دب_ابي_نوت_سوبورتيد_خطأ` | `logfire.db_api.NotSupportedError` | دالة |
| `مكتبة_دب_ابي_وارنينج` | `logfire.db_api.Warning` | دالة |
| `مكتبة_دب_ابي_وبيراتيونال_خطأ` | `logfire.db_api.OperationalError` | دالة |
| `مكتبة_دب_ابي_ينتيرفاك_خطأ` | `logfire.db_api.InterfaceError` | دالة |
| `مكتبة_فاريابليس_إعداد_جلب_افتراضي_نوع_اسم` | `logfire.variables.config.get_default_type_name` | دالة |
| `مكتبة_فاريابليس_إعداد_جلب_ساورك_هينت` | `logfire.variables.config.get_source_hint` | دالة |
| `مكتبة_فاريابليس_إعداد_رولاوت` | `logfire.variables.config.Rollout` | دالة |
| `مكتبة_فاريابليس_إعداد_رولاوت_سيليكت_لابيل` | `logfire.variables.config.Rollout.select_label` | دالة |
| `مكتبة_فاريابليس_إعداد_رولاوت_وفيريد` | `logfire.variables.config.RolloutOverride` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابل_إعداد` | `logfire.variables.config.VariableConfig` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابل_إعداد_ريسولف_قيمة` | `logfire.variables.config.VariableConfig.resolve_value` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابل_إعداد_ريسولف_لابيل` | `logfire.variables.config.VariableConfig.resolve_label` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابل_إعداد_فولو_ريف` | `logfire.variables.config.VariableConfig.follow_ref` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابل_نوع_إعداد` | `logfire.variables.config.VariableTypeConfig` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابليس_إعداد` | `logfire.variables.config.VariablesConfig` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابليس_إعداد_جلب_فاليداتيون_يرورس` | `logfire.variables.config.VariablesConfig.get_validation_errors` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابليس_إعداد_ريسولف_سيرياليزيد_قيمة` | `logfire.variables.config.VariablesConfig.resolve_serialized_value` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابليس_إعداد_فروم_فاريابليس` | `logfire.variables.config.VariablesConfig.from_variables` | دالة |
| `مكتبة_فاريابليس_إعداد_فاريابليس_إعداد_ميرج` | `logfire.variables.config.VariablesConfig.merge` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_دويس_نوت_طابق_ريجيكس` | `logfire.variables.config.ValueDoesNotMatchRegex` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_دويس_نوت_طابق_ريجيكس_مطابقات` | `logfire.variables.config.ValueDoesNotMatchRegex.matches` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_دويس_نوت_يكوال` | `logfire.variables.config.ValueDoesNotEqual` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_دويس_نوت_يكوال_مطابقات` | `logfire.variables.config.ValueDoesNotEqual.matches` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_مطابقات_ريجيكس` | `logfire.variables.config.ValueMatchesRegex` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_مطابقات_ريجيكس_مطابقات` | `logfire.variables.config.ValueMatchesRegex.matches` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_هل_نوت_ين` | `logfire.variables.config.ValueIsNotIn` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_هل_نوت_ين_مطابقات` | `logfire.variables.config.ValueIsNotIn.matches` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_هل_ين` | `logfire.variables.config.ValueIsIn` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_هل_ين_مطابقات` | `logfire.variables.config.ValueIsIn.matches` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_يكوالس` | `logfire.variables.config.ValueEquals` | دالة |
| `مكتبة_فاريابليس_إعداد_قيمة_يكوالس_مطابقات` | `logfire.variables.config.ValueEquals.matches` | دالة |
| `مكتبة_فاريابليس_إعداد_لابيل_ريف` | `logfire.variables.config.LabelRef` | دالة |
| `مكتبة_فاريابليس_إعداد_لابيليد_قيمة` | `logfire.variables.config.LabeledValue` | دالة |
| `مكتبة_فاريابليس_إعداد_لاتيست_فيرسيون` | `logfire.variables.config.LatestVersion` | دالة |
| `مكتبة_فاريابليس_إعداد_مفتاح_هل_بريسينت` | `logfire.variables.config.KeyIsPresent` | دالة |
| `مكتبة_فاريابليس_إعداد_مفتاح_هل_بريسينت_مطابقات` | `logfire.variables.config.KeyIsPresent.matches` | دالة |
| `مكتبة_فاريابليس_إعداد_مفتاح_هل_نوت_بريسينت` | `logfire.variables.config.KeyIsNotPresent` | دالة |
| `مكتبة_فاريابليس_إعداد_مفتاح_هل_نوت_بريسينت_مطابقات` | `logfire.variables.config.KeyIsNotPresent.matches` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير` | `logfire.variables.remote.LogfireRemoteVariableProvider` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_إنشاء_فاريابل` | `logfire.variables.remote.LogfireRemoteVariableProvider.create_variable` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_احذف_فاريابل` | `logfire.variables.remote.LogfireRemoteVariableProvider.delete_variable` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_بدء` | `logfire.variables.remote.LogfireRemoteVariableProvider.start` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_جلب_سيرياليزيد_قيمة` | `logfire.variables.remote.LogfireRemoteVariableProvider.get_serialized_value` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_جلب_سيرياليزيد_قيمة_فور_لابيل` | `logfire.variables.remote.LogfireRemoteVariableProvider.get_serialized_value_for_label` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_جلب_فاريابل_إعداد` | `logfire.variables.remote.LogfireRemoteVariableProvider.get_variable_config` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_جلب_كل_فاريابليس_إعداد` | `logfire.variables.remote.LogfireRemoteVariableProvider.get_all_variables_config` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_حدّث_فاريابل` | `logfire.variables.remote.LogfireRemoteVariableProvider.update_variable` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_ريفريش` | `logfire.variables.remote.LogfireRemoteVariableProvider.refresh` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_شوتدون` | `logfire.variables.remote.LogfireRemoteVariableProvider.shutdown` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_قائمة_فاريابل_أنواع` | `logfire.variables.remote.LogfireRemoteVariableProvider.list_variable_types` | دالة |
| `مكتبة_فاريابليس_ريموت_لوجفير_ريموت_فاريابل_بروفيدير_وبسيرت_فاريابل_نوع` | `logfire.variables.remote.LogfireRemoteVariableProvider.upsert_variable_type` | دالة |
| `مكتبة_فاريابليس_فاريابل_تارجيتينج_كونتيكست` | `logfire.variables.variable.targeting_context` | دالة |
| `مكتبة_فاريابليس_فاريابل_تيمبلات_فاريابل` | `logfire.variables.variable.TemplateVariable` | دالة |
| `مكتبة_فاريابليس_فاريابل_تيمبلات_فاريابل_إلى_إعداد` | `logfire.variables.variable.TemplateVariable.to_config` | دالة |
| `مكتبة_فاريابليس_فاريابل_تيمبلات_فاريابل_جلب` | `logfire.variables.variable.TemplateVariable.get` | دالة |
| `مكتبة_فاريابليس_فاريابل_تيمبلات_فاريابل_جلب_تيمبلات_ينبوتس_ستشيما` | `logfire.variables.variable.TemplateVariable.get_template_inputs_schema` | دالة |
| `مكتبة_فاريابليس_فاريابل_تيمبلات_ينبوتس_ميسماتش_خطأ` | `logfire.variables.variable.TemplateInputsMismatchError` | دالة |
| `مكتبة_فاريابليس_فاريابل_جلب_تيمبلات_ينبوتس_ستشيما` | `logfire.variables.variable.get_template_inputs_schema` | دالة |
| `مكتبة_فاريابليس_فاريابل_ريسولف_فونكتيون` | `logfire.variables.variable.ResolveFunction` | دالة |
| `مكتبة_فاريابليس_فاريابل_فاريابل` | `logfire.variables.variable.Variable` | دالة |
| `مكتبة_فاريابليس_فاريابل_فاريابل_إلى_إعداد` | `logfire.variables.variable.Variable.to_config` | دالة |
| `مكتبة_فاريابليس_فاريابل_فاريابل_جلب` | `logfire.variables.variable.Variable.get` | دالة |
| `مكتبة_فاريابليس_فاريابل_فاريابل_ريفريش` | `logfire.variables.variable.Variable.refresh` | دالة |
| `مكتبة_فاريابليس_فاريابل_فاريابل_ريفريش_تزامن` | `logfire.variables.variable.Variable.refresh_sync` | دالة |
| `مكتبة_فاريابليس_فاريابل_فاريابل_وفيريد` | `logfire.variables.variable.Variable.override` | دالة |
| `مكتبة_فاريابليس_فاريابل_هل_ريسولف_فونكتيون` | `logfire.variables.variable.is_resolve_function` | دالة |
| `مكتبة_فاريابليس_فاريابل_وارن_عند_تيمبلات_ينبوتس_كومبوسيتيون_ميسماتش` | `logfire.variables.variable.warn_on_template_inputs_composition_mismatch` | دالة |
| `مكتبة_فاريابليس_كومبوسيتيون_جد_ريفيرينسيس` | `logfire.variables.composition.find_references` | دالة |
| `مكتبة_فاريابليس_كومبوسيتيون_جد_ريفيرينسيس_اند_يرورس` | `logfire.variables.composition.find_references_and_errors` | دالة |
| `مكتبة_فاريابليس_كومبوسيتيون_فاريابل_كومبوسيتيون_خطأ` | `logfire.variables.composition.VariableCompositionError` | دالة |
| `مكتبة_فاريابليس_كومبوسيتيون_فاريابل_كومبوسيتيون_دورة_خطأ` | `logfire.variables.composition.VariableCompositionCycleError` | دالة |
| `مكتبة_فاريابليس_كومبوسيتيون_كومبوسيد_ريفيرينك` | `logfire.variables.composition.ComposedReference` | دالة |
| `مكتبة_فاريابليس_كومبوسيتيون_يكسباند_ريفيرينسيس` | `logfire.variables.composition.expand_references` | دالة |
| `مكتبة_فاريابليس_كومبوسيتيون_يملك_ريفيرينسيس` | `logfire.variables.composition.has_references` | دالة |
| `مكتبة_فاريابليس_لوكال_لوكال_فاريابل_بروفيدير` | `logfire.variables.local.LocalVariableProvider` | دالة |
| `مكتبة_فاريابليس_لوكال_لوكال_فاريابل_بروفيدير_إنشاء_فاريابل` | `logfire.variables.local.LocalVariableProvider.create_variable` | دالة |
| `مكتبة_فاريابليس_لوكال_لوكال_فاريابل_بروفيدير_احذف_فاريابل` | `logfire.variables.local.LocalVariableProvider.delete_variable` | دالة |
| `مكتبة_فاريابليس_لوكال_لوكال_فاريابل_بروفيدير_جلب_سيرياليزيد_قيمة` | `logfire.variables.local.LocalVariableProvider.get_serialized_value` | دالة |
| `مكتبة_فاريابليس_لوكال_لوكال_فاريابل_بروفيدير_جلب_فاريابل_إعداد` | `logfire.variables.local.LocalVariableProvider.get_variable_config` | دالة |
| `مكتبة_فاريابليس_لوكال_لوكال_فاريابل_بروفيدير_جلب_كل_فاريابليس_إعداد` | `logfire.variables.local.LocalVariableProvider.get_all_variables_config` | دالة |
| `مكتبة_فاريابليس_لوكال_لوكال_فاريابل_بروفيدير_حدّث_فاريابل` | `logfire.variables.local.LocalVariableProvider.update_variable` | دالة |
| `مكتبة_فاريابليس_مجرد_ديسكريبتيون_فرق` | `logfire.variables.abstract.DescriptionDifference` | دالة |
| `مكتبة_فاريابليس_مجرد_ريسولفيد_فاريابل` | `logfire.variables.abstract.ResolvedVariable` | دالة |
| `مكتبة_فاريابليس_مجرد_ريندير_سيرياليزيد_نص` | `logfire.variables.abstract.render_serialized_string` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_اكتب_خطأ` | `logfire.variables.abstract.VariableWriteError` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_الريدي_يكسيستس_خطأ` | `logfire.variables.abstract.VariableAlreadyExistsError` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير` | `logfire.variables.abstract.VariableProvider` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_إنشاء_فاريابل` | `logfire.variables.abstract.VariableProvider.create_variable` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_احذف_فاريابل` | `logfire.variables.abstract.VariableProvider.delete_variable` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_باتش_حدّث` | `logfire.variables.abstract.VariableProvider.batch_update` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_بدء` | `logfire.variables.abstract.VariableProvider.start` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_بوش_إعداد` | `logfire.variables.abstract.VariableProvider.push_config` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_بوش_فاريابل_أنواع` | `logfire.variables.abstract.VariableProvider.push_variable_types` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_بوش_فاريابليس` | `logfire.variables.abstract.VariableProvider.push_variables` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_بول_إعداد` | `logfire.variables.abstract.VariableProvider.pull_config` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_جلب_سيرياليزيد_قيمة` | `logfire.variables.abstract.VariableProvider.get_serialized_value` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_جلب_سيرياليزيد_قيمة_فور_لابيل` | `logfire.variables.abstract.VariableProvider.get_serialized_value_for_label` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_جلب_فاريابل_إعداد` | `logfire.variables.abstract.VariableProvider.get_variable_config` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_جلب_فاريابل_نوع` | `logfire.variables.abstract.VariableProvider.get_variable_type` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_جلب_كل_فاريابليس_إعداد` | `logfire.variables.abstract.VariableProvider.get_all_variables_config` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_حدّث_فاريابل` | `logfire.variables.abstract.VariableProvider.update_variable` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_ريفريش` | `logfire.variables.abstract.VariableProvider.refresh` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_شوتدون` | `logfire.variables.abstract.VariableProvider.shutdown` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_فاليدات_فاريابليس` | `logfire.variables.abstract.VariableProvider.validate_variables` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_قائمة_فاريابل_أنواع` | `logfire.variables.abstract.VariableProvider.list_variable_types` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_بروفيدير_وبسيرت_فاريابل_نوع` | `logfire.variables.abstract.VariableProvider.upsert_variable_type` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_تشانج` | `logfire.variables.abstract.VariableChange` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_ديف` | `logfire.variables.abstract.VariableDiff` | دالة |
| `مكتبة_فاريابليس_مجرد_فاريابل_نوت_فاوند_خطأ` | `logfire.variables.abstract.VariableNotFoundError` | دالة |
| `مكتبة_فاريابليس_مجرد_فاليداتيون_ريبورت` | `logfire.variables.abstract.ValidationReport` | دالة |
| `مكتبة_فاريابليس_مجرد_فاليداتيون_ريبورت_فورمات` | `logfire.variables.abstract.ValidationReport.format` | دالة |
| `مكتبة_فاريابليس_مجرد_لابيل_فاليداتيون_خطأ` | `logfire.variables.abstract.LabelValidationError` | دالة |
| `مكتبة_فاريابليس_مجرد_لابيل_كومباتيبيليتي` | `logfire.variables.abstract.LabelCompatibility` | دالة |
| `مكتبة_فاريابليس_مجرد_نو_وب_فاريابل_بروفيدير` | `logfire.variables.abstract.NoOpVariableProvider` | دالة |
| `مكتبة_فاريابليس_مجرد_نو_وب_فاريابل_بروفيدير_بوش_فاريابليس` | `logfire.variables.abstract.NoOpVariableProvider.push_variables` | دالة |
| `مكتبة_فاريابليس_مجرد_نو_وب_فاريابل_بروفيدير_جلب_سيرياليزيد_قيمة` | `logfire.variables.abstract.NoOpVariableProvider.get_serialized_value` | دالة |
| `مكتبة_فاريابليس_مجرد_نو_وب_فاريابل_بروفيدير_جلب_فاريابل_إعداد` | `logfire.variables.abstract.NoOpVariableProvider.get_variable_config` | دالة |
| `مكتبة_فاريابليس_مجرد_نو_وب_فاريابل_بروفيدير_فاليدات_فاريابليس` | `logfire.variables.abstract.NoOpVariableProvider.validate_variables` | دالة |
| `مكتبة_فاريابليس_ينسور_فاريابليس_ديبيندينسيس` | `logfire.variables.ensure_variables_dependencies` | دالة |
| `مكتبة_كويري_كلينت_اسينك_لوجفير_كويري_كلينت` | `logfire.query_client.AsyncLogfireQueryClient` | دالة |
| `مكتبة_كويري_كلينت_اسينك_لوجفير_كويري_كلينت_كويري_ارو` | `logfire.query_client.AsyncLogfireQueryClient.query_arrow` | دالة |
| `مكتبة_كويري_كلينت_اسينك_لوجفير_كويري_كلينت_كويري_جسون_روس` | `logfire.query_client.AsyncLogfireQueryClient.query_json_rows` | دالة |
| `مكتبة_كويري_كلينت_اسينك_لوجفير_كويري_كلينت_كويري_كسف` | `logfire.query_client.AsyncLogfireQueryClient.query_csv` | دالة |
| `مكتبة_كويري_كلينت_اسينك_لوجفير_كويري_كلينت_معلومات` | `logfire.query_client.AsyncLogfireQueryClient.info` | دالة |
| `مكتبة_كويري_كلينت_اقرأ_توكين_معلومات` | `logfire.query_client.ReadTokenInfo` | دالة |
| `مكتبة_كويري_كلينت_رو_كويري_ريسولتس` | `logfire.query_client.RowQueryResults` | دالة |
| `مكتبة_كويري_كلينت_كولومن_ديتيلس` | `logfire.query_client.ColumnDetails` | دالة |
| `مكتبة_كويري_كلينت_كويري_ريكويست_خطأ` | `logfire.query_client.QueryRequestError` | دالة |
| `مكتبة_كويري_كلينت_كويري_معدل_ليميتيد_خطأ` | `logfire.query_client.QueryRateLimitedError` | دالة |
| `مكتبة_كويري_كلينت_كويري_يكسيكوتيون_خطأ` | `logfire.query_client.QueryExecutionError` | دالة |
| `مكتبة_كويري_كلينت_لوجفير_كويري_كلينت` | `logfire.query_client.LogfireQueryClient` | دالة |
| `مكتبة_كويري_كلينت_لوجفير_كويري_كلينت_كويري_ارو` | `logfire.query_client.LogfireQueryClient.query_arrow` | دالة |
| `مكتبة_كويري_كلينت_لوجفير_كويري_كلينت_كويري_جسون_روس` | `logfire.query_client.LogfireQueryClient.query_json_rows` | دالة |
| `مكتبة_كويري_كلينت_لوجفير_كويري_كلينت_كويري_كسف` | `logfire.query_client.LogfireQueryClient.query_csv` | دالة |
| `مكتبة_كويري_كلينت_لوجفير_كويري_كلينت_معلومات` | `logfire.query_client.LogfireQueryClient.info` | دالة |
| `مكتبة_كويري_كلينت_معلومات_ريكويست_خطأ` | `logfire.query_client.InfoRequestError` | دالة |
| `مكتبة_كويري_كلينت_ونيكسبيكتيد_ريسبونس_خطأ` | `logfire.query_client.UnexpectedResponseError` | دالة |
| `مكتبة_لوجورو_هاندلير` | `logfire.loguru_handler` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت` | `logfire.experimental.api_client.AsyncLogfireAPIClient` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_أضف_كاسيس` | `logfire.experimental.api_client.AsyncLogfireAPIClient.add_cases` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_إنشاء_داتاسيت` | `logfire.experimental.api_client.AsyncLogfireAPIClient.create_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_احذف_داتاسيت` | `logfire.experimental.api_client.AsyncLogfireAPIClient.delete_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_احذف_كاس` | `logfire.experimental.api_client.AsyncLogfireAPIClient.delete_case` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_بوش_داتاسيت` | `logfire.experimental.api_client.AsyncLogfireAPIClient.push_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_جلب_داتاسيت` | `logfire.experimental.api_client.AsyncLogfireAPIClient.get_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_جلب_كاس` | `logfire.experimental.api_client.AsyncLogfireAPIClient.get_case` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_حدّث_داتاسيت` | `logfire.experimental.api_client.AsyncLogfireAPIClient.update_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_حدّث_كاس` | `logfire.experimental.api_client.AsyncLogfireAPIClient.update_case` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_قائمة_داتاسيتس` | `logfire.experimental.api_client.AsyncLogfireAPIClient.list_datasets` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_اسينك_لوجفير_API_كلينت_قائمة_كاسيس` | `logfire.experimental.api_client.AsyncLogfireAPIClient.list_cases` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_داتاسيت_ابي_خطأ` | `logfire.experimental.api_client.DatasetApiError` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_داتاسيت_ديتيل` | `logfire.experimental.api_client.DatasetDetail` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_داتاسيت_سوماري` | `logfire.experimental.api_client.DatasetSummary` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_داتاسيت_نوت_فاوند_خطأ` | `logfire.experimental.api_client.DatasetNotFoundError` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_كاس_بيانات` | `logfire.experimental.api_client.CaseData` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_كاس_ديتيل` | `logfire.experimental.api_client.CaseDetail` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_كاس_نوت_فاوند_خطأ` | `logfire.experimental.api_client.CaseNotFoundError` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت` | `logfire.experimental.api_client.LogfireAPIClient` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_أضف_كاسيس` | `logfire.experimental.api_client.LogfireAPIClient.add_cases` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_إنشاء_داتاسيت` | `logfire.experimental.api_client.LogfireAPIClient.create_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_احذف_داتاسيت` | `logfire.experimental.api_client.LogfireAPIClient.delete_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_احذف_كاس` | `logfire.experimental.api_client.LogfireAPIClient.delete_case` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_بوش_داتاسيت` | `logfire.experimental.api_client.LogfireAPIClient.push_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_جلب_داتاسيت` | `logfire.experimental.api_client.LogfireAPIClient.get_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_جلب_كاس` | `logfire.experimental.api_client.LogfireAPIClient.get_case` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_حدّث_داتاسيت` | `logfire.experimental.api_client.LogfireAPIClient.update_dataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_حدّث_كاس` | `logfire.experimental.api_client.LogfireAPIClient.update_case` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_قائمة_داتاسيتس` | `logfire.experimental.api_client.LogfireAPIClient.list_datasets` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_لوجفير_API_كلينت_قائمة_كاسيس` | `logfire.experimental.api_client.LogfireAPIClient.list_cases` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_يفالواتور_سبيك` | `logfire.experimental.api_client.EvaluatorSpec` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_يكسبورتيد_داتاسيت` | `logfire.experimental.api_client.ExportedDataset` | دالة |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_يكسبورتيد_كاس` | `logfire.experimental.api_client.ExportedCase` | دالة |
| `مكتبة_يكسبيريمينتال_انوتاتيونس_جلب_تراسيبارينت` | `logfire.experimental.annotations.get_traceparent` | دالة |
| `مكتبة_يكسبيريمينتال_انوتاتيونس_راو_انوتات_سبان` | `logfire.experimental.annotations.raw_annotate_span` | دالة |
| `مكتبة_يكسبيريمينتال_انوتاتيونس_ريكورد_فيدباك` | `logfire.experimental.annotations.record_feedback` | دالة |
| `مكتبة_يكسيبتيونس_لوجفير_إعداد_خطأ` | `logfire.exceptions.LogfireConfigError` | دالة |
| `مكتبة_يكسيبتيونس_لوجفير_سيرفير_وارنينج` | `logfire.exceptions.LogfireServerWarning` | دالة |
| `مكتبة_ينتيجراتيونس_بسيكوبج_كومينتير_خيارات` | `logfire.integrations.psycopg.CommenterOptions` | دالة |
| `مكتبة_ينتيجراتيونس_بيدانتيك_بلوجين_سيتينجس` | `logfire.integrations.pydantic.PluginSettings` | دالة |
| `مكتبة_ينتيجراتيونس_بيدانتيك_جلب_بيدانتيك_بلوجين_إعداد` | `logfire.integrations.pydantic.get_pydantic_plugin_config` | دالة |
| `مكتبة_ينتيجراتيونس_بيدانتيك_جلب_ستشيما_اسم` | `logfire.integrations.pydantic.get_schema_name` | دالة |
| `مكتبة_ينتيجراتيونس_بيدانتيك_ضبط_بيدانتيك_بلوجين_إعداد` | `logfire.integrations.pydantic.set_pydantic_plugin_config` | دالة |
| `مكتبة_ينتيجراتيونس_بيدانتيك_لوجفير_بيدانتيك_بلوجين` | `logfire.integrations.pydantic.LogfirePydanticPlugin` | دالة |
| `مكتبة_ينتيجراتيونس_بيدانتيك_لوجفير_بيدانتيك_بلوجين_جديد_ستشيما_فاليداتور` | `logfire.integrations.pydantic.LogfirePydanticPlugin.new_schema_validator` | دالة |
| `مكتبة_ينتيجراتيونس_بيدانتيك_لوجفير_سيتينجس` | `logfire.integrations.pydantic.LogfireSettings` | دالة |
| `مكتبة_ينتيجراتيونس_تسجيل_لوجفير_تسجيل_هاندلير` | `logfire.integrations.logging.LogfireLoggingHandler` | دالة |
| `مكتبة_ينتيجراتيونس_تسجيل_لوجفير_تسجيل_هاندلير_فيل_اتريبوتيس` | `logfire.integrations.logging.LogfireLoggingHandler.fill_attributes` | دالة |
| `مكتبة_ينتيجراتيونس_تسجيل_لوجفير_تسجيل_هاندلير_يميت` | `logfire.integrations.logging.LogfireLoggingHandler.emit` | دالة |
| `مكتبة_ينتيجراتيونس_ريديس_ريسبونس_هوك` | `logfire.integrations.redis.ResponseHook` | دالة |
| `مكتبة_ينتيجراتيونس_ريديس_ريكويست_هوك` | `logfire.integrations.redis.RequestHook` | دالة |
| `مكتبة_ينتيجراتيونس_ستروكتلوج_لوجفير_بروسيسور` | `logfire.integrations.structlog.LogfireProcessor` | دالة |
| `مكتبة_ينتيجراتيونس_سقلالتشيمي_كومينتير_خيارات` | `logfire.integrations.sqlalchemy.CommenterOptions` | دالة |
| `مكتبة_ينتيجراتيونس_فلاسك_كومينتير_خيارات` | `logfire.integrations.flask.CommenterOptions` | دالة |
| `مكتبة_ينتيجراتيونس_هتبكس_ريسبونس_معلومات` | `logfire.integrations.httpx.ResponseInfo` | دالة |
| `مكتبة_ينتيجراتيونس_هتبكس_ريكويست_معلومات` | `logfire.integrations.httpx.RequestInfo` | دالة |
| `مكتبة_أنواع_TYPE_تشيكينج` | `logfire.types.TYPE_CHECKING` | ثابت |
| `مكتبة_أنواع_اتريبوتيس_LOG_LEVEL_NUM_KEY` | `logfire.types.ATTRIBUTES_LOG_LEVEL_NUM_KEY` | ثابت |
| `مكتبة_أنواع_سيرفير_ريسبونس_رد_نداء_هيلبير_وارنينج_هيدير_NAME` | `logfire.types.ServerResponseCallbackHelper.WARNING_HEADER_NAME` | ثابت |
| `مكتبة_دب_ابي_TYPE_تشيكينج` | `logfire.db_api.TYPE_CHECKING` | ثابت |
| `مكتبة_دب_ابي_افتراضي_LIMIT` | `logfire.db_api.DEFAULT_LIMIT` | ثابت |
| `مكتبة_فاريابليس_TYPE_تشيكينج` | `logfire.variables.TYPE_CHECKING` | ثابت |
| `مكتبة_فاريابليس_ريموت_TYPE_تشيكينج` | `logfire.variables.remote.TYPE_CHECKING` | ثابت |
| `مكتبة_فاريابليس_ريموت_UA_هيدير` | `logfire.variables.remote.UA_HEADER` | ثابت |
| `مكتبة_فاريابليس_ريموت_فيرسيون` | `logfire.variables.remote.VERSION` | ثابت |
| `مكتبة_فاريابليس_فاريابل_TYPE_تشيكينج` | `logfire.variables.variable.TYPE_CHECKING` | ثابت |
| `مكتبة_فاريابليس_كومبوسيتيون_MAX_كومبوسيتيون_DEPTH` | `logfire.variables.composition.MAX_COMPOSITION_DEPTH` | ثابت |
| `مكتبة_فاريابليس_مجرد_ANSI_BOLD` | `logfire.variables.abstract.ANSI_BOLD` | ثابت |
| `مكتبة_فاريابليس_مجرد_ANSI_CYAN` | `logfire.variables.abstract.ANSI_CYAN` | ثابت |
| `مكتبة_فاريابليس_مجرد_ANSI_DIM` | `logfire.variables.abstract.ANSI_DIM` | ثابت |
| `مكتبة_فاريابليس_مجرد_ANSI_GRAY` | `logfire.variables.abstract.ANSI_GRAY` | ثابت |
| `مكتبة_فاريابليس_مجرد_ANSI_GREEN` | `logfire.variables.abstract.ANSI_GREEN` | ثابت |
| `مكتبة_فاريابليس_مجرد_ANSI_RED` | `logfire.variables.abstract.ANSI_RED` | ثابت |
| `مكتبة_فاريابليس_مجرد_ANSI_RESET` | `logfire.variables.abstract.ANSI_RESET` | ثابت |
| `مكتبة_فاريابليس_مجرد_ANSI_يلو` | `logfire.variables.abstract.ANSI_YELLOW` | ثابت |
| `مكتبة_فاريابليس_مجرد_TYPE_تشيكينج` | `logfire.variables.abstract.TYPE_CHECKING` | ثابت |
| `مكتبة_فيرسيون` | `logfire.VERSION` | ثابت |
| `مكتبة_فيرسيون_فيرسيون` | `logfire.version.VERSION` | ثابت |
| `مكتبة_كويري_كلينت_TYPE_تشيكينج` | `logfire.query_client.TYPE_CHECKING` | ثابت |
| `مكتبة_كويري_كلينت_فيرسيون` | `logfire.query_client.VERSION` | ثابت |
| `مكتبة_يكسبيريمينتال_ابي_كلينت_TYPE_تشيكينج` | `logfire.experimental.api_client.TYPE_CHECKING` | ثابت |
| `مكتبة_يكسبيريمينتال_انوتاتيونس_اتريبوتيس_SPAN_TYPE_KEY` | `logfire.experimental.annotations.ATTRIBUTES_SPAN_TYPE_KEY` | ثابت |
| `مكتبة_يكسبيريمينتال_انوتاتيونس_اتريبوتيس_ميساج_KEY` | `logfire.experimental.annotations.ATTRIBUTES_MESSAGE_KEY` | ثابت |
| `مكتبة_يكسبيريمينتال_انوتاتيونس_تراسيبارينت_NAME` | `logfire.experimental.annotations.TRACEPARENT_NAME` | ثابت |
| `مكتبة_ينتيجراتيونس_بيدانتيك_TYPE_تشيكينج` | `logfire.integrations.pydantic.TYPE_CHECKING` | ثابت |
| `مكتبة_ينتيجراتيونس_تسجيل_TYPE_تشيكينج` | `logfire.integrations.logging.TYPE_CHECKING` | ثابت |
| `مكتبة_ينتيجراتيونس_تسجيل_اتريبوتيس_TAGS_KEY` | `logfire.integrations.logging.ATTRIBUTES_TAGS_KEY` | ثابت |
| `مكتبة_ينتيجراتيونس_تسجيل_اتريبوتيس_تسجيل_ARGS_KEY` | `logfire.integrations.logging.ATTRIBUTES_LOGGING_ARGS_KEY` | ثابت |
| `مكتبة_ينتيجراتيونس_تسجيل_اتريبوتيس_تسجيل_NAME` | `logfire.integrations.logging.ATTRIBUTES_LOGGING_NAME` | ثابت |
| `مكتبة_ينتيجراتيونس_تسجيل_اتريبوتيس_ميساج_KEY` | `logfire.integrations.logging.ATTRIBUTES_MESSAGE_KEY` | ثابت |
| `مكتبة_ينتيجراتيونس_تسجيل_اتريبوتيس_ميساج_تيمبلات_KEY` | `logfire.integrations.logging.ATTRIBUTES_MESSAGE_TEMPLATE_KEY` | ثابت |
| `مكتبة_ينتيجراتيونس_تسجيل_كريتيكال` | `logfire.integrations.logging.CRITICAL` | ثابت |
| `مكتبة_ينتيجراتيونس_تسجيل_نوتسيت` | `logfire.integrations.logging.NOTSET` | ثابت |
| `مكتبة_ينتيجراتيونس_ستروكتلوج_TYPE_تشيكينج` | `logfire.integrations.structlog.TYPE_CHECKING` | ثابت |
| `مكتبة_ينتيجراتيونس_ستروكتلوج_اتريبوتيس_TAGS_KEY` | `logfire.integrations.structlog.ATTRIBUTES_TAGS_KEY` | ثابت |
| `مكتبة_ينتيجراتيونس_ستروكتلوج_اتريبوتيس_ميساج_KEY` | `logfire.integrations.structlog.ATTRIBUTES_MESSAGE_KEY` | ثابت |
| `مكتبة_ينتيجراتيونس_فلاسك_TYPE_تشيكينج` | `logfire.integrations.flask.TYPE_CHECKING` | ثابت |
| `مكتبة_ينتيجراتيونس_هتبكس_TYPE_تشيكينج` | `logfire.integrations.httpx.TYPE_CHECKING` | ثابت |
| `مكتبة_ينتيجراتيونس_وسجي_TYPE_تشيكينج` | `logfire.integrations.wsgi.TYPE_CHECKING` | ثابت |
