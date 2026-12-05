# مكتبة pyhf للغة APL

مكتبة pyhf للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pyhf`.

## التثبيت

```
عمار مكتبة تحميل pyhf
```

أو من داخل مشروعك:

```apl
استورد pyhf
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pyhf`، فلازم تكون متسطبة:

```
pip install pyhf
```

## الكلمات اللي بتضيفها

**228 عنصراً عربياً** (الدوال: 226، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيهف_باتشسيت_باتش` | `pyhf.patchset.Patch` | دالة |
| `بيهف_باتشسيت_باتش_ضبط` | `pyhf.patchset.PatchSet` | دالة |
| `بيهف_باتشسيت_باتش_ضبط_ابلي` | `pyhf.patchset.PatchSet.apply` | دالة |
| `بيهف_باتشسيت_باتش_ضبط_فيريفي` | `pyhf.patchset.PatchSet.verify` | دالة |
| `بيهف_باراميتيرس_بارامسيتس_بارامسيت` | `pyhf.parameters.paramsets.paramset` | دالة |
| `بيهف_باراميتيرس_بارامسيتس_كونسترينيد_بارامسيت` | `pyhf.parameters.paramsets.constrained_paramset` | دالة |
| `بيهف_باراميتيرس_بارامسيتس_كونسترينيد_حسب_بويسون` | `pyhf.parameters.paramsets.constrained_by_poisson` | دالة |
| `بيهف_باراميتيرس_بارامسيتس_كونسترينيد_حسب_بويسون_ويدث` | `pyhf.parameters.paramsets.constrained_by_poisson.width` | دالة |
| `بيهف_باراميتيرس_بارامسيتس_كونسترينيد_حسب_نورمال` | `pyhf.parameters.paramsets.constrained_by_normal` | دالة |
| `بيهف_باراميتيرس_بارامسيتس_كونسترينيد_حسب_نورمال_ويدث` | `pyhf.parameters.paramsets.constrained_by_normal.width` | دالة |
| `بيهف_باراميتيرس_بارامسيتس_ونكونسترينيد` | `pyhf.parameters.paramsets.unconstrained` | دالة |
| `بيهف_باراميتيرس_بارامفيو_بارام_فيوير` | `pyhf.parameters.paramview.ParamViewer` | دالة |
| `بيهف_باراميتيرس_بارامفيو_بارام_فيوير_جلب` | `pyhf.parameters.paramview.ParamViewer.get` | دالة |
| `بيهف_باراميتيرس_بارامفيو_يكستراكت_فهرس_اكسيس` | `pyhf.parameters.paramview.extract_index_access` | دالة |
| `بيهف_باراميتيرس_وتيلس_ريدوك_بارامسيتس_ريكويريمينتس` | `pyhf.parameters.utils.reduce_paramsets_requirements` | دالة |
| `بيهف_بدف_موديل` | `pyhf.pdf.Model` | دالة |
| `بيهف_بدف_موديل_بدف` | `pyhf.pdf.Model.pdf` | دالة |
| `بيهف_بدف_موديل_كونسترينت_لوجبدف` | `pyhf.pdf.Model.constraint_logpdf` | دالة |
| `بيهف_بدف_موديل_لوجبدف` | `pyhf.pdf.Model.logpdf` | دالة |
| `بيهف_بدف_موديل_ماك_بدف` | `pyhf.pdf.Model.make_pdf` | دالة |
| `بيهف_بدف_موديل_مينلوجبدف` | `pyhf.pdf.Model.mainlogpdf` | دالة |
| `بيهف_بدف_موديل_يكسبيكتيد_اكتوالداتا` | `pyhf.pdf.Model.expected_actualdata` | دالة |
| `بيهف_بدف_موديل_يكسبيكتيد_اوكسداتا` | `pyhf.pdf.Model.expected_auxdata` | دالة |
| `بيهف_بدف_موديل_يكسبيكتيد_بيانات` | `pyhf.pdf.Model.expected_data` | دالة |
| `بيهف_بروبابيليتي_بويسون` | `pyhf.probability.Poisson` | دالة |
| `بيهف_بروبابيليتي_بويسون_يكسبيكتيد_بيانات` | `pyhf.probability.Poisson.expected_data` | دالة |
| `بيهف_بروبابيليتي_سيمولتانياوس` | `pyhf.probability.Simultaneous` | دالة |
| `بيهف_بروبابيليتي_سيمولتانياوس_سجل_بروب` | `pyhf.probability.Simultaneous.log_prob` | دالة |
| `بيهف_بروبابيليتي_سيمولتانياوس_عينة` | `pyhf.probability.Simultaneous.sample` | دالة |
| `بيهف_بروبابيليتي_سيمولتانياوس_يكسبيكتيد_بيانات` | `pyhf.probability.Simultaneous.expected_data` | دالة |
| `بيهف_بروبابيليتي_نورمال` | `pyhf.probability.Normal` | دالة |
| `بيهف_بروبابيليتي_نورمال_يكسبيكتيد_بيانات` | `pyhf.probability.Normal.expected_data` | دالة |
| `بيهف_بروبابيليتي_ينديبيندينت` | `pyhf.probability.Independent` | دالة |
| `بيهف_بروبابيليتي_ينديبيندينت_سجل_بروب` | `pyhf.probability.Independent.log_prob` | دالة |
| `بيهف_تيبينج_PDF` | `pyhf.typing.PDF` | دالة |
| `بيهف_تيبينج_PDF_سجل_بروب` | `pyhf.typing.PDF.log_prob` | دالة |
| `بيهف_تيبينج_PDF_عينة` | `pyhf.typing.PDF.sample` | دالة |
| `بيهف_تيبينج_إعداد` | `pyhf.typing.Config` | دالة |
| `بيهف_تيبينج_باراميتير` | `pyhf.typing.Parameter` | دالة |
| `بيهف_تيبينج_باراميتير_أساس` | `pyhf.typing.ParameterBase` | دالة |
| `بيهف_تيبينج_تشانيل` | `pyhf.typing.Channel` | دالة |
| `بيهف_تيبينج_تينسور_باكيند` | `pyhf.typing.TensorBackend` | دالة |
| `بيهف_تيبينج_حالة_خطأ` | `pyhf.typing.StatError` | دالة |
| `بيهف_تيبينج_شاب_سيس` | `pyhf.typing.ShapeSys` | دالة |
| `بيهف_تيبينج_شاب_عامل` | `pyhf.typing.ShapeFactor` | دالة |
| `بيهف_تيبينج_عينة` | `pyhf.typing.Sample` | دالة |
| `بيهف_تيبينج_عينة_أساس` | `pyhf.typing.SampleBase` | دالة |
| `بيهف_تيبينج_لومي_سيس` | `pyhf.typing.LumiSys` | دالة |
| `بيهف_تيبينج_موديفير_أساس` | `pyhf.typing.ModifierBase` | دالة |
| `بيهف_تيبينج_ميسوريمينت` | `pyhf.typing.Measurement` | دالة |
| `بيهف_تيبينج_نورم_سيس` | `pyhf.typing.NormSys` | دالة |
| `بيهف_تيبينج_نورم_سيس_بيانات` | `pyhf.typing.NormSysData` | دالة |
| `بيهف_تيبينج_نورم_عامل` | `pyhf.typing.NormFactor` | دالة |
| `بيهف_تيبينج_هيستو_سيس` | `pyhf.typing.HistoSys` | دالة |
| `بيهف_تيبينج_هيستو_سيس_بيانات` | `pyhf.typing.HistoSysData` | دالة |
| `بيهف_تيبينج_وبتيميزير` | `pyhf.typing.Optimizer` | دالة |
| `بيهف_تيبينج_وبسيرفاتيون` | `pyhf.typing.Observation` | دالة |
| `بيهف_تيبينج_وركسباك` | `pyhf.typing.Workspace` | دالة |
| `بيهف_ريدكسمل_امسح_فيليكاتش` | `pyhf.readxml.clear_filecache` | دالة |
| `بيهف_ريدكسمل_بارس` | `pyhf.readxml.parse` | دالة |
| `بيهف_ريدكسمل_بروسيس_بيانات` | `pyhf.readxml.process_data` | دالة |
| `بيهف_ريدكسمل_بروسيس_تشانيل` | `pyhf.readxml.process_channel` | دالة |
| `بيهف_ريدكسمل_بروسيس_عينة` | `pyhf.readxml.process_sample` | دالة |
| `بيهف_ريدكسمل_بروسيس_ميسوريمينتس` | `pyhf.readxml.process_measurements` | دالة |
| `بيهف_ريدكسمل_ديدوب_باراميتيرس` | `pyhf.readxml.dedupe_parameters` | دالة |
| `بيهف_ريدكسمل_ريسولفير_فاكتوري` | `pyhf.readxml.resolver_factory` | دالة |
| `بيهف_ريدكسمل_يكستراكت_خطأ` | `pyhf.readxml.extract_error` | دالة |
| `بيهف_ريدكسمل_يمبورت_روت_هيستوجرام` | `pyhf.readxml.import_root_histogram` | دالة |
| `بيهف_ستشيما_ستشيما` | `pyhf.schema.Schema` | دالة |
| `بيهف_ستشيما_فاليداتور_فاليدات` | `pyhf.schema.validator.validate` | دالة |
| `بيهف_ستشيما_لودير_حمّل_ستشيما` | `pyhf.schema.loader.load_schema` | دالة |
| `بيهف_سيمبليموديلس_كوريلاتيد_باكجراوند` | `pyhf.simplemodels.correlated_background` | دالة |
| `بيهف_سيمبليموديلس_ونكوريلاتيد_باكجراوند` | `pyhf.simplemodels.uncorrelated_background` | دالة |
| `بيهف_كومبات_بارامسيت_إلى_روتناميس` | `pyhf.compat.paramset_to_rootnames` | دالة |
| `بيهف_كومبات_ينتيربريت_روتنام` | `pyhf.compat.interpret_rootname` | دالة |
| `بيهف_كونتريب_فيز_برازيل_برازيل_باند_كوليكتيون` | `pyhf.contrib.viz.brazil.BrazilBandCollection` | دالة |
| `بيهف_كونتريب_فيز_برازيل_بلوت_برازيل_باند` | `pyhf.contrib.viz.brazil.plot_brazil_band` | دالة |
| `بيهف_كونتريب_فيز_برازيل_بلوت_ريسولتس` | `pyhf.contrib.viz.brazil.plot_results` | دالة |
| `بيهف_كونتريب_فيز_برازيل_بلوت_كلس_كومبونينتس` | `pyhf.contrib.viz.brazil.plot_cls_components` | دالة |
| `بيهف_كونتريب_وتيلس_دونلود` | `pyhf.contrib.utils.download` | دالة |
| `بيهف_كونسترينتس_بويسون_كونسترينت_كومبينيد` | `pyhf.constraints.poisson_constraint_combined` | دالة |
| `بيهف_كونسترينتس_بويسون_كونسترينت_كومبينيد_لوجبدف` | `pyhf.constraints.poisson_constraint_combined.logpdf` | دالة |
| `بيهف_كونسترينتس_بويسون_كونسترينت_كومبينيد_ماك_بدف` | `pyhf.constraints.poisson_constraint_combined.make_pdf` | دالة |
| `بيهف_كونسترينتس_بويسون_كونسترينت_كومبينيد_يملك_بدف` | `pyhf.constraints.poisson_constraint_combined.has_pdf` | دالة |
| `بيهف_كونسترينتس_جاوسيان_كونسترينت_كومبينيد` | `pyhf.constraints.gaussian_constraint_combined` | دالة |
| `بيهف_كونسترينتس_جاوسيان_كونسترينت_كومبينيد_لوجبدف` | `pyhf.constraints.gaussian_constraint_combined.logpdf` | دالة |
| `بيهف_كونسترينتس_جاوسيان_كونسترينت_كومبينيد_ماك_بدف` | `pyhf.constraints.gaussian_constraint_combined.make_pdf` | دالة |
| `بيهف_كونسترينتس_جاوسيان_كونسترينت_كومبينيد_يملك_بدف` | `pyhf.constraints.gaussian_constraint_combined.has_pdf` | دالة |
| `بيهف_موديفيرس_ستاتيرور_ريكويريد_بارسيت` | `pyhf.modifiers.staterror.required_parset` | دالة |
| `بيهف_موديفيرس_ستاتيرور_ستاتيرور_بويلدير` | `pyhf.modifiers.staterror.staterror_builder` | دالة |
| `بيهف_موديفيرس_ستاتيرور_ستاتيرور_بويلدير_ألحق` | `pyhf.modifiers.staterror.staterror_builder.append` | دالة |
| `بيهف_موديفيرس_ستاتيرور_ستاتيرور_بويلدير_فيناليز` | `pyhf.modifiers.staterror.staterror_builder.finalize` | دالة |
| `بيهف_موديفيرس_ستاتيرور_ستاتيرور_بويلدير_كوليكت` | `pyhf.modifiers.staterror.staterror_builder.collect` | دالة |
| `بيهف_موديفيرس_ستاتيرور_ستاتيرور_كومبينيد` | `pyhf.modifiers.staterror.staterror_combined` | دالة |
| `بيهف_موديفيرس_ستاتيرور_ستاتيرور_كومبينيد_ابلي` | `pyhf.modifiers.staterror.staterror_combined.apply` | دالة |
| `بيهف_موديفيرس_شابيسيس_ريكويريد_بارسيت` | `pyhf.modifiers.shapesys.required_parset` | دالة |
| `بيهف_موديفيرس_شابيسيس_شابيسيس_بويلدير` | `pyhf.modifiers.shapesys.shapesys_builder` | دالة |
| `بيهف_موديفيرس_شابيسيس_شابيسيس_بويلدير_ألحق` | `pyhf.modifiers.shapesys.shapesys_builder.append` | دالة |
| `بيهف_موديفيرس_شابيسيس_شابيسيس_بويلدير_فيناليز` | `pyhf.modifiers.shapesys.shapesys_builder.finalize` | دالة |
| `بيهف_موديفيرس_شابيسيس_شابيسيس_بويلدير_كوليكت` | `pyhf.modifiers.shapesys.shapesys_builder.collect` | دالة |
| `بيهف_موديفيرس_شابيسيس_شابيسيس_كومبينيد` | `pyhf.modifiers.shapesys.shapesys_combined` | دالة |
| `بيهف_موديفيرس_شابيسيس_شابيسيس_كومبينيد_ابلي` | `pyhf.modifiers.shapesys.shapesys_combined.apply` | دالة |
| `بيهف_موديفيرس_شابيفاكتور_ريكويريد_بارسيت` | `pyhf.modifiers.shapefactor.required_parset` | دالة |
| `بيهف_موديفيرس_شابيفاكتور_شابيفاكتور_بويلدير` | `pyhf.modifiers.shapefactor.shapefactor_builder` | دالة |
| `بيهف_موديفيرس_شابيفاكتور_شابيفاكتور_بويلدير_ألحق` | `pyhf.modifiers.shapefactor.shapefactor_builder.append` | دالة |
| `بيهف_موديفيرس_شابيفاكتور_شابيفاكتور_بويلدير_فيناليز` | `pyhf.modifiers.shapefactor.shapefactor_builder.finalize` | دالة |
| `بيهف_موديفيرس_شابيفاكتور_شابيفاكتور_بويلدير_كوليكت` | `pyhf.modifiers.shapefactor.shapefactor_builder.collect` | دالة |
| `بيهف_موديفيرس_شابيفاكتور_شابيفاكتور_كومبينيد` | `pyhf.modifiers.shapefactor.shapefactor_combined` | دالة |
| `بيهف_موديفيرس_شابيفاكتور_شابيفاكتور_كومبينيد_ابلي` | `pyhf.modifiers.shapefactor.shapefactor_combined.apply` | دالة |
| `بيهف_موديفيرس_لومي_ريكويريد_بارسيت` | `pyhf.modifiers.lumi.required_parset` | دالة |
| `بيهف_موديفيرس_لومي_لومي_بويلدير` | `pyhf.modifiers.lumi.lumi_builder` | دالة |
| `بيهف_موديفيرس_لومي_لومي_بويلدير_ألحق` | `pyhf.modifiers.lumi.lumi_builder.append` | دالة |
| `بيهف_موديفيرس_لومي_لومي_بويلدير_فيناليز` | `pyhf.modifiers.lumi.lumi_builder.finalize` | دالة |
| `بيهف_موديفيرس_لومي_لومي_بويلدير_كوليكت` | `pyhf.modifiers.lumi.lumi_builder.collect` | دالة |
| `بيهف_موديفيرس_لومي_لومي_كومبينيد` | `pyhf.modifiers.lumi.lumi_combined` | دالة |
| `بيهف_موديفيرس_لومي_لومي_كومبينيد_ابلي` | `pyhf.modifiers.lumi.lumi_combined.apply` | دالة |
| `بيهف_موديفيرس_نورمسيس_ريكويريد_بارسيت` | `pyhf.modifiers.normsys.required_parset` | دالة |
| `بيهف_موديفيرس_نورمسيس_نورمسيس_بويلدير` | `pyhf.modifiers.normsys.normsys_builder` | دالة |
| `بيهف_موديفيرس_نورمسيس_نورمسيس_بويلدير_ألحق` | `pyhf.modifiers.normsys.normsys_builder.append` | دالة |
| `بيهف_موديفيرس_نورمسيس_نورمسيس_بويلدير_فيناليز` | `pyhf.modifiers.normsys.normsys_builder.finalize` | دالة |
| `بيهف_موديفيرس_نورمسيس_نورمسيس_بويلدير_كوليكت` | `pyhf.modifiers.normsys.normsys_builder.collect` | دالة |
| `بيهف_موديفيرس_نورمسيس_نورمسيس_كومبينيد` | `pyhf.modifiers.normsys.normsys_combined` | دالة |
| `بيهف_موديفيرس_نورمسيس_نورمسيس_كومبينيد_ابلي` | `pyhf.modifiers.normsys.normsys_combined.apply` | دالة |
| `بيهف_موديفيرس_نورمفاكتور_ريكويريد_بارسيت` | `pyhf.modifiers.normfactor.required_parset` | دالة |
| `بيهف_موديفيرس_نورمفاكتور_نورمفاكتور_بويلدير` | `pyhf.modifiers.normfactor.normfactor_builder` | دالة |
| `بيهف_موديفيرس_نورمفاكتور_نورمفاكتور_بويلدير_ألحق` | `pyhf.modifiers.normfactor.normfactor_builder.append` | دالة |
| `بيهف_موديفيرس_نورمفاكتور_نورمفاكتور_بويلدير_فيناليز` | `pyhf.modifiers.normfactor.normfactor_builder.finalize` | دالة |
| `بيهف_موديفيرس_نورمفاكتور_نورمفاكتور_بويلدير_كوليكت` | `pyhf.modifiers.normfactor.normfactor_builder.collect` | دالة |
| `بيهف_موديفيرس_نورمفاكتور_نورمفاكتور_كومبينيد` | `pyhf.modifiers.normfactor.normfactor_combined` | دالة |
| `بيهف_موديفيرس_نورمفاكتور_نورمفاكتور_كومبينيد_ابلي` | `pyhf.modifiers.normfactor.normfactor_combined.apply` | دالة |
| `بيهف_موديفيرس_هيستوسيس_ريكويريد_بارسيت` | `pyhf.modifiers.histosys.required_parset` | دالة |
| `بيهف_موديفيرس_هيستوسيس_هيستوسيس_بويلدير` | `pyhf.modifiers.histosys.histosys_builder` | دالة |
| `بيهف_موديفيرس_هيستوسيس_هيستوسيس_بويلدير_ألحق` | `pyhf.modifiers.histosys.histosys_builder.append` | دالة |
| `بيهف_موديفيرس_هيستوسيس_هيستوسيس_بويلدير_فيناليز` | `pyhf.modifiers.histosys.histosys_builder.finalize` | دالة |
| `بيهف_موديفيرس_هيستوسيس_هيستوسيس_بويلدير_كوليكت` | `pyhf.modifiers.histosys.histosys_builder.collect` | دالة |
| `بيهف_موديفيرس_هيستوسيس_هيستوسيس_كومبينيد` | `pyhf.modifiers.histosys.histosys_combined` | دالة |
| `بيهف_موديفيرس_هيستوسيس_هيستوسيس_كومبينيد_ابلي` | `pyhf.modifiers.histosys.histosys_combined.apply` | دالة |
| `بيهف_وتيلس_خيارات_فروم_يقديليمسترينج` | `pyhf.utils.options_from_eqdelimstring` | دالة |
| `بيهف_وتيلس_ديجيست` | `pyhf.utils.digest` | دالة |
| `بيهف_وتيلس_سيتاتيون` | `pyhf.utils.citation` | دالة |
| `بيهف_وتيلس_فولوم_ماونت_مسار` | `pyhf.utils.VolumeMountPath` | دالة |
| `بيهف_وتيلس_فولوم_ماونت_مسار_كونفيرت` | `pyhf.utils.VolumeMountPath.convert` | دالة |
| `بيهف_وتيلس_يق_ديليم_نص_بارام_نوع` | `pyhf.utils.EqDelimStringParamType` | دالة |
| `بيهف_وتيلس_يق_ديليم_نص_بارام_نوع_كونفيرت` | `pyhf.utils.EqDelimStringParamType.convert` | دالة |
| `بيهف_وركسباك_وركسباك` | `pyhf.workspace.Workspace` | دالة |
| `بيهف_وركسباك_وركسباك_برون` | `pyhf.workspace.Workspace.prune` | دالة |
| `بيهف_وركسباك_وركسباك_بويلد` | `pyhf.workspace.Workspace.build` | دالة |
| `بيهف_وركسباك_وركسباك_بيانات` | `pyhf.workspace.Workspace.data` | دالة |
| `بيهف_وركسباك_وركسباك_جلب_ميسوريمينت` | `pyhf.workspace.Workspace.get_measurement` | دالة |
| `بيهف_وركسباك_وركسباك_رينام` | `pyhf.workspace.Workspace.rename` | دالة |
| `بيهف_وركسباك_وركسباك_كومبين` | `pyhf.workspace.Workspace.combine` | دالة |
| `بيهف_وركسباك_وركسباك_مرتب` | `pyhf.workspace.Workspace.sorted` | دالة |
| `بيهف_وركسباك_وركسباك_موديل` | `pyhf.workspace.Workspace.model` | دالة |
| `بيهف_وريتيكسمل_بويلد_بيانات` | `pyhf.writexml.build_data` | دالة |
| `بيهف_وريتيكسمل_بويلد_تشانيل` | `pyhf.writexml.build_channel` | دالة |
| `بيهف_وريتيكسمل_بويلد_عينة` | `pyhf.writexml.build_sample` | دالة |
| `بيهف_وريتيكسمل_بويلد_موديفير` | `pyhf.writexml.build_modifier` | دالة |
| `بيهف_وريتيكسمل_بويلد_ميسوريمينت` | `pyhf.writexml.build_measurement` | دالة |
| `بيهف_وريتيكسمل_وريتيكسمل` | `pyhf.writexml.writexml` | دالة |
| `بيهف_وريتيكسمل_يندينت` | `pyhf.writexml.indent` | دالة |
| `بيهف_يفينتس_تريجير` | `pyhf.events.trigger` | دالة |
| `بيهف_يفينتس_ديسابل` | `pyhf.events.disable` | دالة |
| `بيهف_يفينتس_ريجيستير` | `pyhf.events.register` | دالة |
| `بيهف_يفينتس_سوبسكريب` | `pyhf.events.subscribe` | دالة |
| `بيهف_يفينتس_كالابليس` | `pyhf.events.Callables` | دالة |
| `بيهف_يفينتس_كالابليس_ألحق` | `pyhf.events.Callables.append` | دالة |
| `بيهف_يفينتس_نوب` | `pyhf.events.noop` | دالة |
| `بيهف_يفينتس_ينابل` | `pyhf.events.enable` | دالة |
| `بيهف_يكسيبتيونس_باتش_ضبط_فيريفيكاتيون_خطأ` | `pyhf.exceptions.PatchSetVerificationError` | دالة |
| `بيهف_يكسيبتيونس_ستشيما_نوت_فاوند` | `pyhf.exceptions.SchemaNotFound` | دالة |
| `بيهف_يكسيبتيونس_فيليد_مينيميزاتيون` | `pyhf.exceptions.FailedMinimization` | دالة |
| `بيهف_يكسيبتيونس_ونسبيسيفيد_POI` | `pyhf.exceptions.UnspecifiedPOI` | دالة |
| `بيهف_يكسيبتيونس_ونسوبورتيد` | `pyhf.exceptions.Unsupported` | دالة |
| `بيهف_يكسيبتيونس_يمبورت_باكيند_خطأ` | `pyhf.exceptions.ImportBackendError` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_ارتشيف` | `pyhf.exceptions.InvalidArchive` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_ارتشيف_هوست` | `pyhf.exceptions.InvalidArchiveHost` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_اسم_ريوس` | `pyhf.exceptions.InvalidNameReuse` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_باتش_ضبط` | `pyhf.exceptions.InvalidPatchSet` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_باتش_لوكوب` | `pyhf.exceptions.InvalidPatchLookup` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_باكيند` | `pyhf.exceptions.InvalidBackend` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_بدف_باراميتيرس` | `pyhf.exceptions.InvalidPdfParameters` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_بدف_بيانات` | `pyhf.exceptions.InvalidPdfData` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_تيست_ستاتيستيك` | `pyhf.exceptions.InvalidTestStatistic` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_سبيسيفيكاتيون` | `pyhf.exceptions.InvalidSpecification` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_موديفير` | `pyhf.exceptions.InvalidModifier` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_موديل` | `pyhf.exceptions.InvalidModel` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_ميسوريمينت` | `pyhf.exceptions.InvalidMeasurement` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_وبتيميزير` | `pyhf.exceptions.InvalidOptimizer` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_وركسباك_وبيراتيون` | `pyhf.exceptions.InvalidWorkspaceOperation` | دالة |
| `بيهف_يكسيبتيونس_ينفاليد_ينتيرب_كود` | `pyhf.exceptions.InvalidInterpCode` | دالة |
| `بيهف_ينتيربولاتورس_جلب` | `pyhf.interpolators.get` | دالة |
| `بيهف_ينفير_تيست_إحصاءات_تمو` | `pyhf.infer.test_statistics.tmu` | دالة |
| `بيهف_ينفير_تيست_إحصاءات_تمو_تيلد` | `pyhf.infer.test_statistics.tmu_tilde` | دالة |
| `بيهف_ينفير_تيست_إحصاءات_ق_0` | `pyhf.infer.test_statistics.q0` | دالة |
| `بيهف_ينفير_تيست_إحصاءات_قمو` | `pyhf.infer.test_statistics.qmu` | دالة |
| `بيهف_ينفير_تيست_إحصاءات_قمو_تيلد` | `pyhf.infer.test_statistics.qmu_tilde` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_تيست_حالة_ديستريبوتيون` | `pyhf.infer.calculators.AsymptoticTestStatDistribution` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_تيست_حالة_ديستريبوتيون_بفالوي` | `pyhf.infer.calculators.AsymptoticTestStatDistribution.pvalue` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_تيست_حالة_ديستريبوتيون_كدف` | `pyhf.infer.calculators.AsymptoticTestStatDistribution.cdf` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_تيست_حالة_ديستريبوتيون_يكسبيكتيد_قيمة` | `pyhf.infer.calculators.AsymptoticTestStatDistribution.expected_value` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_كالكولاتور` | `pyhf.infer.calculators.AsymptoticCalculator` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_كالكولاتور_بفالويس` | `pyhf.infer.calculators.AsymptoticCalculator.pvalues` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_كالكولاتور_تيستستاتيستيك` | `pyhf.infer.calculators.AsymptoticCalculator.teststatistic` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_كالكولاتور_ديستريبوتيونس` | `pyhf.infer.calculators.AsymptoticCalculator.distributions` | دالة |
| `بيهف_ينفير_كالكولاتورس_اسيمبتوتيك_كالكولاتور_يكسبيكتيد_بفالويس` | `pyhf.infer.calculators.AsymptoticCalculator.expected_pvalues` | دالة |
| `بيهف_ينفير_كالكولاتورس_توي_كالكولاتور` | `pyhf.infer.calculators.ToyCalculator` | دالة |
| `بيهف_ينفير_كالكولاتورس_توي_كالكولاتور_بفالويس` | `pyhf.infer.calculators.ToyCalculator.pvalues` | دالة |
| `بيهف_ينفير_كالكولاتورس_توي_كالكولاتور_تيستستاتيستيك` | `pyhf.infer.calculators.ToyCalculator.teststatistic` | دالة |
| `بيهف_ينفير_كالكولاتورس_توي_كالكولاتور_ديستريبوتيونس` | `pyhf.infer.calculators.ToyCalculator.distributions` | دالة |
| `بيهف_ينفير_كالكولاتورس_توي_كالكولاتور_يكسبيكتيد_بفالويس` | `pyhf.infer.calculators.ToyCalculator.expected_pvalues` | دالة |
| `بيهف_ينفير_كالكولاتورس_جينيرات_اسيموف_بيانات` | `pyhf.infer.calculators.generate_asimov_data` | دالة |
| `بيهف_ينفير_كالكولاتورس_هيبو_تيست_فيت_ريسولتس` | `pyhf.infer.calculators.HypoTestFitResults` | دالة |
| `بيهف_ينفير_كالكولاتورس_يمبيريكال_ديستريبوتيون` | `pyhf.infer.calculators.EmpiricalDistribution` | دالة |
| `بيهف_ينفير_كالكولاتورس_يمبيريكال_ديستريبوتيون_بفالوي` | `pyhf.infer.calculators.EmpiricalDistribution.pvalue` | دالة |
| `بيهف_ينفير_كالكولاتورس_يمبيريكال_ديستريبوتيون_يكسبيكتيد_قيمة` | `pyhf.infer.calculators.EmpiricalDistribution.expected_value` | دالة |
| `بيهف_ينفير_مل_تويك_نل` | `pyhf.infer.mle.twice_nll` | دالة |
| `بيهف_ينفير_مل_ثابت_بوي_فيت` | `pyhf.infer.mle.fixed_poi_fit` | دالة |
| `بيهف_ينفير_مل_فيت` | `pyhf.infer.mle.fit` | دالة |
| `بيهف_ينفير_هيبوتيست` | `pyhf.infer.hypotest` | دالة |
| `بيهف_ينفير_وتيلس_إنشاء_كالكولاتور` | `pyhf.infer.utils.create_calculator` | دالة |
| `بيهف_ينفير_وتيلس_جلب_تيست_حالة` | `pyhf.infer.utils.get_test_stat` | دالة |
| `بيهف_ينفير_وتيلس_كل_بويس_فلوتينج` | `pyhf.infer.utils.all_pois_floating` | دالة |
| `بيهف_ينفير_ينتيرفالس_وبير_ليميتس_تومس_748_سكان` | `pyhf.infer.intervals.upper_limits.toms748_scan` | دالة |
| `بيهف_ينفير_ينتيرفالس_وبير_ليميتس_لينير_جريد_سكان` | `pyhf.infer.intervals.upper_limits.linear_grid_scan` | دالة |
| `بيهف_ينفير_ينتيرفالس_وبير_ليميتس_وبير_حد` | `pyhf.infer.intervals.upper_limits.upper_limit` | دالة |
| `بيهف_ينفير_ينتيرفالس_وبيرليميت` | `pyhf.infer.intervals.upperlimit` | دالة |
| `بيهف_ستشيما_فاريابليس_ستشيما_BASE` | `pyhf.schema.variables.SCHEMA_BASE` | ثابت |
| `بيهف_ستشيما_فاريابليس_ستشيما_فيرسيون` | `pyhf.schema.variables.SCHEMA_VERSION` | ثابت |
