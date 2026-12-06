# مكتبة ezdwg للغة APL

مكتبة ezdwg للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `ezdwg`.

## التثبيت

```
عمار مكتبة تحميل ezdwg
```

أو من داخل مشروعك:

```apl
استورد ezdwg
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `ezdwg`، فلازم تكون متسطبة:

```
pip install ezdwg
```

## الكلمات اللي بتضيفها

**221 عنصراً عربياً** (الدوال: 176، الثوابت: 45).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يزدوج_جراف_اقرأ_جراف` | `ezdwg.graph.read_graph` | دالة |
| `يزدوج_جراف_بلوك_هيدير_ريكورد` | `ezdwg.graph.BlockHeaderRecord` | دالة |
| `يزدوج_جراف_دوكومينت_جراف` | `ezdwg.graph.DocumentGraph` | دالة |
| `يزدوج_جراف_دوكومينت_جراف_جلب_بلوك_هيدير` | `ezdwg.graph.DocumentGraph.get_block_header` | دالة |
| `يزدوج_جراف_دوكومينت_جراف_جلب_لير` | `ezdwg.graph.DocumentGraph.get_layer` | دالة |
| `يزدوج_جراف_دوكومينت_جراف_جلب_وبجيكت` | `ezdwg.graph.DocumentGraph.get_object` | دالة |
| `يزدوج_جراف_دوكومينت_جراف_يدجيس_إلى` | `ezdwg.graph.DocumentGraph.edges_to` | دالة |
| `يزدوج_جراف_دوكومينت_جراف_يدجيس_فروم` | `ezdwg.graph.DocumentGraph.edges_from` | دالة |
| `يزدوج_جراف_لير_ريكورد` | `ezdwg.graph.LayerRecord` | دالة |
| `يزدوج_جراف_هيدير_هاندليس` | `ezdwg.graph.HeaderHandles` | دالة |
| `يزدوج_جراف_هيدير_هاندليس_جلب` | `ezdwg.graph.HeaderHandles.get` | دالة |
| `يزدوج_جراف_وبجيكت_نود` | `ezdwg.graph.ObjectNode` | دالة |
| `يزدوج_جراف_وبجيكت_يدج` | `ezdwg.graph.ObjectEdge` | دالة |
| `يزدوج_جراف_ينتيتي_كومون_بيانات` | `ezdwg.graph.EntityCommonData` | دالة |
| `يزدوج_دراوينج_بلوك_تابل` | `ezdwg.drawing.BlockTable` | دالة |
| `يزدوج_دراوينج_بلوك_تابل_احذف` | `ezdwg.drawing.BlockTable.delete` | دالة |
| `يزدوج_دراوينج_بلوك_تابل_جديد` | `ezdwg.drawing.BlockTable.new` | دالة |
| `يزدوج_دراوينج_بلوك_لياوت` | `ezdwg.drawing.BlockLayout` | دالة |
| `يزدوج_دراوينج_جديد` | `ezdwg.drawing.new` | دالة |
| `يزدوج_دراوينج_دراوينج` | `ezdwg.drawing.Drawing` | دالة |
| `يزدوج_دراوينج_دراوينج_بابيرسباك` | `ezdwg.drawing.Drawing.paperspace` | دالة |
| `يزدوج_دراوينج_دراوينج_ريندير_ديمينسيون` | `ezdwg.drawing.Drawing.render_dimension` | دالة |
| `يزدوج_دراوينج_دراوينج_ساف` | `ezdwg.drawing.Drawing.save` | دالة |
| `يزدوج_دراوينج_دراوينج_ضبط_بابير` | `ezdwg.drawing.Drawing.set_paper` | دالة |
| `يزدوج_دراوينج_دراوينج_فروم_دوكومينت` | `ezdwg.drawing.Drawing.from_document` | دالة |
| `يزدوج_دراوينج_دراوينج_موديلسباك` | `ezdwg.drawing.Drawing.modelspace` | دالة |
| `يزدوج_دراوينج_دراوينج_يكسبورت_دوج` | `ezdwg.drawing.Drawing.export_dwg` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت` | `ezdwg.drawing.EditableLayout` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_3_دفاك` | `ezdwg.drawing.EditableLayout.add_3dface` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_اتديف` | `ezdwg.drawing.EditableLayout.add_attdef` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_اتريب` | `ezdwg.drawing.EditableLayout.add_attrib` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_ارك` | `ezdwg.drawing.EditableLayout.add_arc` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_اليجنيد_ديم` | `ezdwg.drawing.EditableLayout.add_aligned_dim` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_انجولار_ديم` | `ezdwg.drawing.EditableLayout.add_angular_dim` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_بلوكريف` | `ezdwg.drawing.EditableLayout.add_blockref` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_بوليلين_2_د` | `ezdwg.drawing.EditableLayout.add_polyline2d` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_بوليلين_3_د` | `ezdwg.drawing.EditableLayout.add_polyline3d` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_بوينت` | `ezdwg.drawing.EditableLayout.add_point` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_تراك` | `ezdwg.drawing.EditableLayout.add_trace` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_دياميتير_ديم` | `ezdwg.drawing.EditableLayout.add_diameter_dim` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_ديمينسيون` | `ezdwg.drawing.EditableLayout.add_dimension` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_راديوس_ديم` | `ezdwg.drawing.EditableLayout.add_radius_dim` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_ري` | `ezdwg.drawing.EditableLayout.add_ray` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_سبلين` | `ezdwg.drawing.EditableLayout.add_spline` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_سبلين_فيت` | `ezdwg.drawing.EditableLayout.add_spline_fit` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_سطر` | `ezdwg.drawing.EditableLayout.add_line` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_سوليد` | `ezdwg.drawing.EditableLayout.add_solid` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_سيركل` | `ezdwg.drawing.EditableLayout.add_circle` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_فيوبورت` | `ezdwg.drawing.EditableLayout.add_viewport` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_كسلين` | `ezdwg.drawing.EditableLayout.add_xline` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_لوبوليلين` | `ezdwg.drawing.EditableLayout.add_lwpolyline` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_لينير_ديم` | `ezdwg.drawing.EditableLayout.add_linear_dim` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_متيكست` | `ezdwg.drawing.EditableLayout.add_mtext` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_نص` | `ezdwg.drawing.EditableLayout.add_text` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_هاتش` | `ezdwg.drawing.EditableLayout.add_hatch` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_وردينات_ديم` | `ezdwg.drawing.EditableLayout.add_ordinate_dim` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_يليبس` | `ezdwg.drawing.EditableLayout.add_ellipse` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_يماج` | `ezdwg.drawing.EditableLayout.add_image` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_أضف_ينتيتي` | `ezdwg.drawing.EditableLayout.add_entity` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_اتريبس` | `ezdwg.drawing.EditableLayout.attribs` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_احذف` | `ezdwg.drawing.EditableLayout.delete` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_تكرار_ينتيتيس` | `ezdwg.drawing.EditableLayout.iter_entities` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_جلب` | `ezdwg.drawing.EditableLayout.get` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_حدّث` | `ezdwg.drawing.EditableLayout.update` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_كويري` | `ezdwg.drawing.EditableLayout.query` | دالة |
| `يزدوج_دراوينج_يديتابل_لياوت_يكسبورت_دوج` | `ezdwg.drawing.EditableLayout.export_dwg` | دالة |
| `يزدوج_دوكومينت_اقرأ` | `ezdwg.document.read` | دالة |
| `يزدوج_دوكومينت_امسح_ديكود_كاتشيس` | `ezdwg.document.clear_decode_caches` | دالة |
| `يزدوج_دوكومينت_دوكومينت` | `ezdwg.document.Document` | دالة |
| `يزدوج_دوكومينت_دوكومينت_ابلي_لير_حالة` | `ezdwg.document.Document.apply_layer_state` | دالة |
| `يزدوج_دوكومينت_دوكومينت_بابيرسباك` | `ezdwg.document.Document.paperspace` | دالة |
| `يزدوج_دوكومينت_دوكومينت_بلوت` | `ezdwg.document.Document.plot` | دالة |
| `يزدوج_دوكومينت_دوكومينت_جراف` | `ezdwg.document.Document.graph` | دالة |
| `يزدوج_دوكومينت_دوكومينت_ديف_لير_حالة` | `ezdwg.document.Document.diff_layer_state` | دالة |
| `يزدوج_دوكومينت_دوكومينت_ديمستيليس` | `ezdwg.document.Document.dimstyles` | دالة |
| `يزدوج_دوكومينت_دوكومينت_فيوبورت_وفيريديس` | `ezdwg.document.Document.viewport_overrides` | دالة |
| `يزدوج_دوكومينت_دوكومينت_لياوتس` | `ezdwg.document.Document.layouts` | دالة |
| `يزدوج_دوكومينت_دوكومينت_لير_حالة` | `ezdwg.document.Document.layer_state` | دالة |
| `يزدوج_دوكومينت_دوكومينت_لير_ستاتيس` | `ezdwg.document.Document.layer_states` | دالة |
| `يزدوج_دوكومينت_دوكومينت_لير_صفّي` | `ezdwg.document.Document.layer_filter` | دالة |
| `يزدوج_دوكومينت_دوكومينت_لير_صفّي_تري` | `ezdwg.document.Document.layer_filter_tree` | دالة |
| `يزدوج_دوكومينت_دوكومينت_لير_فيلتيرس` | `ezdwg.document.Document.layer_filters` | دالة |
| `يزدوج_دوكومينت_دوكومينت_ليرس` | `ezdwg.document.Document.layers` | دالة |
| `يزدوج_دوكومينت_دوكومينت_لينيتيبيس` | `ezdwg.document.Document.linetypes` | دالة |
| `يزدوج_دوكومينت_دوكومينت_موديلسباك` | `ezdwg.document.Document.modelspace` | دالة |
| `يزدوج_دوكومينت_دوكومينت_هيدير_فاريابليس` | `ezdwg.document.Document.header_variables` | دالة |
| `يزدوج_دوكومينت_دوكومينت_يديت` | `ezdwg.document.Document.edit` | دالة |
| `يزدوج_دوكومينت_دوكومينت_يكسبورت_دكسف` | `ezdwg.document.Document.export_dxf` | دالة |
| `يزدوج_دوكومينت_دوكومينت_يكسبورت_دوج` | `ezdwg.document.Document.export_dwg` | دالة |
| `يزدوج_دوكومينت_دوكومينت_ينتيتي_بلاسيمينت` | `ezdwg.document.Document.entity_placement` | دالة |
| `يزدوج_دوكومينت_دوكومينت_ينتيتيس` | `ezdwg.document.Document.entities` | دالة |
| `يزدوج_دوكومينت_لياوت` | `ezdwg.document.Layout` | دالة |
| `يزدوج_دوكومينت_لياوت_بلوت` | `ezdwg.document.Layout.plot` | دالة |
| `يزدوج_دوكومينت_لياوت_تكرار_ينتيتيس` | `ezdwg.document.Layout.iter_entities` | دالة |
| `يزدوج_دوكومينت_لياوت_كويري` | `ezdwg.document.Layout.query` | دالة |
| `يزدوج_دوكومينت_لياوت_يكسبورت_دكسف` | `ezdwg.document.Layout.export_dxf` | دالة |
| `يزدوج_دوكومينت_لياوت_يكسبورت_دوج` | `ezdwg.document.Layout.export_dwg` | دالة |
| `يزدوج_راو_ديكود_ونكنون_يمبيديد_نص_ينتيتيس` | `ezdwg.raw.decode_unknown_embedded_text_entities` | دالة |
| `يزدوج_ريندير_بلوت` | `ezdwg.render.plot` | دالة |
| `يزدوج_ريندير_بلوت_لياوت` | `ezdwg.render.plot_layout` | دالة |
| `يزدوج_ستريمينج_جديد_ستريمينج` | `ezdwg.streaming.new_streaming` | دالة |
| `يزدوج_ستريمينج_ستريمينج_بلوك_تابل` | `ezdwg.streaming.StreamingBlockTable` | دالة |
| `يزدوج_ستريمينج_ستريمينج_بلوك_تابل_احذف` | `ezdwg.streaming.StreamingBlockTable.delete` | دالة |
| `يزدوج_ستريمينج_ستريمينج_بلوك_تابل_جديد` | `ezdwg.streaming.StreamingBlockTable.new` | دالة |
| `يزدوج_ستريمينج_ستريمينج_بلوك_لياوت` | `ezdwg.streaming.StreamingBlockLayout` | دالة |
| `يزدوج_ستريمينج_ستريمينج_دراوينج` | `ezdwg.streaming.StreamingDrawing` | دالة |
| `يزدوج_ستريمينج_ستريمينج_دراوينج_ساف` | `ezdwg.streaming.StreamingDrawing.save` | دالة |
| `يزدوج_ستريمينج_ستريمينج_لياوت` | `ezdwg.streaming.StreamingLayout` | دالة |
| `يزدوج_ستريمينج_ستريمينج_لياوت_أضف_اتريب` | `ezdwg.streaming.StreamingLayout.add_attrib` | دالة |
| `يزدوج_ستريمينج_ستريمينج_لياوت_اتريبس` | `ezdwg.streaming.StreamingLayout.attribs` | دالة |
| `يزدوج_ستريمينج_ستريمينج_لياوت_احذف` | `ezdwg.streaming.StreamingLayout.delete` | دالة |
| `يزدوج_ستريمينج_ستريمينج_لياوت_جلب` | `ezdwg.streaming.StreamingLayout.get` | دالة |
| `يزدوج_ستريمينج_ستريمينج_لياوت_حدّث` | `ezdwg.streaming.StreamingLayout.update` | دالة |
| `يزدوج_ستريمينج_ستريمينج_لياوت_كويري` | `ezdwg.streaming.StreamingLayout.query` | دالة |
| `يزدوج_كلي_مين` | `ezdwg.cli.main` | دالة |
| `يزدوج_كونفيرت_إلى_دكسف` | `ezdwg.convert.to_dxf` | دالة |
| `يزدوج_كونفيرت_إلى_دوج` | `ezdwg.convert.to_dwg` | دالة |
| `يزدوج_كونفيرت_اكتب_نتيجة` | `ezdwg.convert.WriteResult` | دالة |
| `يزدوج_كونفيرت_كونفيرت_نتيجة` | `ezdwg.convert.ConvertResult` | دالة |
| `يزدوج_لير_ستاتيس_اقرأ_فيوبورت_فروزين_ليرس` | `ezdwg.layer_states.read_viewport_frozen_layers` | دالة |
| `يزدوج_لير_ستاتيس_اقرأ_لير_فب_وفيريديس` | `ezdwg.layer_states.read_layer_vp_overrides` | دالة |
| `يزدوج_لير_ستاتيس_بويلد_فيوبورت_وفيريد_تابل` | `ezdwg.layer_states.build_viewport_override_table` | دالة |
| `يزدوج_لير_ستاتيس_بويلد_لير_حالة_تابل` | `ezdwg.layer_states.build_layer_state_table` | دالة |
| `يزدوج_لير_ستاتيس_فيوبورت_وفيريد_تابل` | `ezdwg.layer_states.ViewportOverrideTable` | دالة |
| `يزدوج_لير_ستاتيس_فيوبورت_وفيريد_تابل_إحصاءات` | `ezdwg.layer_states.ViewportOverrideTable.stats` | دالة |
| `يزدوج_لير_ستاتيس_فيوبورت_وفيريد_تابل_جلب_بروبيرتي` | `ezdwg.layer_states.ViewportOverrideTable.get_property` | دالة |
| `يزدوج_لير_ستاتيس_فيوبورت_وفيريد_تابل_ضبط_بروبيرتي` | `ezdwg.layer_states.ViewportOverrideTable.set_property` | دالة |
| `يزدوج_لير_ستاتيس_فيوبورت_وفيريد_تابل_ضبط_فروزين` | `ezdwg.layer_states.ViewportOverrideTable.set_frozen` | دالة |
| `يزدوج_لير_ستاتيس_فيوبورت_وفيريد_تابل_هل_فروزين` | `ezdwg.layer_states.ViewportOverrideTable.is_frozen` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة` | `ezdwg.layer_states.LayerState` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_إلى_قاموس` | `ezdwg.layer_states.LayerState.to_dict` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ابلي` | `ezdwg.layer_states.LayerState.apply` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_تابل` | `ezdwg.layer_states.LayerStateTable` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_تابل_جلب` | `ezdwg.layer_states.LayerStateTable.get` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_تابل_ريسولوتيون_إحصاءات` | `ezdwg.layer_states.LayerStateTable.resolution_stats` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_تابل_فيوبورت_هيدير_إحصاءات` | `ezdwg.layer_states.LayerStateTable.viewport_header_stats` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_تابل_ناميس` | `ezdwg.layer_states.LayerStateTable.names` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_جلب` | `ezdwg.layer_states.LayerState.get` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ديف` | `ezdwg.layer_states.LayerState.diff` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ديف_2` | `ezdwg.layer_states.LayerStateDiff` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ديف_إلى_قاموس` | `ezdwg.layer_states.LayerStateDiff.to_dict` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ديف_ينتري` | `ezdwg.layer_states.LayerStateDiffEntry` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ديف_ينتري_إلى_قاموس` | `ezdwg.layer_states.LayerStateDiffEntry.to_dict` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ريسولوتيون_إحصاءات` | `ezdwg.layer_states.LayerState.resolution_stats` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس` | `ezdwg.layer_states.LayerStateMasks` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ينتري` | `ezdwg.layer_states.LayerStateEntry` | دالة |
| `يزدوج_لير_ستاتيس_لير_حالة_ينتري_إلى_قاموس` | `ezdwg.layer_states.LayerStateEntry.to_dict` | دالة |
| `يزدوج_لير_فيلتيرس_بويلد_لير_صفّي_تابل` | `ezdwg.layer_filters.build_layer_filter_table` | دالة |
| `يزدوج_لير_فيلتيرس_بويلد_لير_صفّي_تري` | `ezdwg.layer_filters.build_layer_filter_tree` | دالة |
| `يزدوج_لير_فيلتيرس_ديكود_لير_صفّي_ناميس` | `ezdwg.layer_filters.decode_layer_filter_names` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي` | `ezdwg.layer_filters.LayerFilter` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_تابل` | `ezdwg.layer_filters.LayerFilterTable` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_تابل_اس_مابينج` | `ezdwg.layer_filters.LayerFilterTable.as_mapping` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_تابل_جلب` | `ezdwg.layer_filters.LayerFilterTable.get` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_تابل_ناميس` | `ezdwg.layer_filters.LayerFilterTable.names` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_تري` | `ezdwg.layer_filters.LayerFilterTree` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_تري_جلب` | `ezdwg.layer_filters.LayerFilterTree.get` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_تري_ناميس` | `ezdwg.layer_filters.LayerFilterTree.names` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_تري_والك` | `ezdwg.layer_filters.LayerFilterTree.walk` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_جد` | `ezdwg.layer_filters.LayerFilter.find` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_مطابقات_اسم` | `ezdwg.layer_filters.LayerFilter.matches_name` | دالة |
| `يزدوج_لير_فيلتيرس_لير_صفّي_والك` | `ezdwg.layer_filters.LayerFilter.walk` | دالة |
| `يزدوج_ليرس_بويلد_لير_تابل` | `ezdwg.layers.build_layer_table` | دالة |
| `يزدوج_ليرس_لير` | `ezdwg.layers.Layer` | دالة |
| `يزدوج_ليرس_لير_إلى_قاموس` | `ezdwg.layers.Layer.to_dict` | دالة |
| `يزدوج_ليرس_لير_بروبيرتي_نوت_يمبليمينتيد` | `ezdwg.layers.LayerPropertyNotImplemented` | دالة |
| `يزدوج_ليرس_لير_تابل` | `ezdwg.layers.LayerTable` | دالة |
| `يزدوج_ليرس_لير_تابل_إلى_ريكوردس` | `ezdwg.layers.LayerTable.to_records` | دالة |
| `يزدوج_ليرس_لير_تابل_جلب` | `ezdwg.layers.LayerTable.get` | دالة |
| `يزدوج_ليرس_لير_تابل_حسب_هاندل` | `ezdwg.layers.LayerTable.by_handle` | دالة |
| `يزدوج_ليرس_لير_تابل_ريبلاك_لير` | `ezdwg.layers.LayerTable.replace_layer` | دالة |
| `يزدوج_لينيويغت_فاليدات_كوستوم_تابل` | `ezdwg.lineweight.validate_custom_table` | دالة |
| `يزدوج_لينيويغت_لينيويغت_إلى_م` | `ezdwg.lineweight.lineweight_to_mm` | دالة |
| `يزدوج_مين` | `ezdwg.main` | دالة |
| `يزدوج_ينتيتي_ينتيتي` | `ezdwg.entity.Entity` | دالة |
| `يزدوج_ينتيتي_ينتيتي_إلى_بوينتس` | `ezdwg.entity.Entity.to_points` | دالة |
| `يزدوج_دراوينج_MODEL_فيوبورت_ستاتوس` | `ezdwg.drawing.MODEL_VIEWPORT_STATUS` | ثابت |
| `يزدوج_دراوينج_TYPE_تشيكينج` | `ezdwg.drawing.TYPE_CHECKING` | ثابت |
| `يزدوج_دراوينج_WRITE_BATCH` | `ezdwg.drawing.WRITE_BATCH` | ثابت |
| `يزدوج_دراوينج_فيوبورت_لوكيد` | `ezdwg.drawing.VIEWPORT_LOCKED` | ثابت |
| `يزدوج_دوكومينت_TYPE_تشيكينج` | `ezdwg.document.TYPE_CHECKING` | ثابت |
| `يزدوج_ستريمينج_MAX_ينتيتيس` | `ezdwg.streaming.MAX_ENTITIES` | ثابت |
| `يزدوج_ستريمينج_TYPE_تشيكينج` | `ezdwg.streaming.TYPE_CHECKING` | ثابت |
| `يزدوج_ستريمينج_WRITE_BATCH` | `ezdwg.streaming.WRITE_BATCH` | ثابت |
| `يزدوج_كونفيرت_TYPE_تشيكينج` | `ezdwg.convert.TYPE_CHECKING` | ثابت |
| `يزدوج_لير_ستاتيس_FLAG_NO_PLOT` | `ezdwg.layer_states.FLAG_NO_PLOT` | ثابت |
| `يزدوج_لير_ستاتيس_FLAG_OFF` | `ezdwg.layer_states.FLAG_OFF` | ثابت |
| `يزدوج_لير_ستاتيس_FLAG_فروزين` | `ezdwg.layer_states.FLAG_FROZEN` | ثابت |
| `يزدوج_لير_ستاتيس_FLAG_فروزين_IN_NEW_فيوبورتس` | `ezdwg.layer_states.FLAG_FROZEN_IN_NEW_VIEWPORTS` | ثابت |
| `يزدوج_لير_ستاتيس_FLAG_لوكيد` | `ezdwg.layer_states.FLAG_LOCKED` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_COLOR` | `ezdwg.layer_states.GROUP_COLOR` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_FLAGS` | `ezdwg.layer_states.GROUP_FLAGS` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_LAYER_NAME` | `ezdwg.layer_states.GROUP_LAYER_NAME` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_LAYER_هاندل` | `ezdwg.layer_states.GROUP_LAYER_HANDLE` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_MASK` | `ezdwg.layer_states.GROUP_MASK` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_TRUE_COLOR` | `ezdwg.layer_states.GROUP_TRUE_COLOR` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_بلوتستيل` | `ezdwg.layer_states.GROUP_PLOTSTYLE` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_ترانسبارينسي` | `ezdwg.layer_states.GROUP_TRANSPARENCY` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_ديسكريبتيون` | `ezdwg.layer_states.GROUP_DESCRIPTION` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_فيوبورت_CODE` | `ezdwg.layer_states.GROUP_VIEWPORT_CODE` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_كورينت_VP` | `ezdwg.layer_states.GROUP_CURRENT_VP` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_لينيتيب` | `ezdwg.layer_states.GROUP_LINETYPE` | ثابت |
| `يزدوج_لير_ستاتيس_GROUP_لينيويغت` | `ezdwg.layer_states.GROUP_LINEWEIGHT` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_COLOR` | `ezdwg.layer_states.LayerStateMasks.COLOR` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_LINE_TYPE` | `ezdwg.layer_states.LayerStateMasks.LINE_TYPE` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_LINE_ويغت` | `ezdwg.layer_states.LayerStateMasks.LINE_WEIGHT` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_NEW_فيوبورت` | `ezdwg.layer_states.LayerStateMasks.NEW_VIEWPORT` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_ON` | `ezdwg.layer_states.LayerStateMasks.ON` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_PLOT` | `ezdwg.layer_states.LayerStateMasks.PLOT` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_PLOT_STYLE` | `ezdwg.layer_states.LayerStateMasks.PLOT_STYLE` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_ترانسبارينسي` | `ezdwg.layer_states.LayerStateMasks.TRANSPARENCY` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_فروزين` | `ezdwg.layer_states.LayerStateMasks.FROZEN` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_كورينت_فيوبورت` | `ezdwg.layer_states.LayerStateMasks.CURRENT_VIEWPORT` | ثابت |
| `يزدوج_لير_ستاتيس_لير_حالة_ماسكس_لوكيد` | `ezdwg.layer_states.LayerStateMasks.LOCKED` | ثابت |
| `يزدوج_لير_فيلتيرس_GROUP_FLAGS` | `ezdwg.layer_filters.GROUP_FLAGS` | ثابت |
| `يزدوج_لير_فيلتيرس_GROUP_NAME_ALT` | `ezdwg.layer_filters.GROUP_NAME_ALT` | ثابت |
| `يزدوج_لير_فيلتيرس_GROUP_نص` | `ezdwg.layer_filters.GROUP_STRING` | ثابت |
| `يزدوج_لير_فيلتيرس_GROUP_يكسبريسيون` | `ezdwg.layer_filters.GROUP_EXPRESSION` | ثابت |
| `يزدوج_لينيويغت_افتراضي` | `ezdwg.lineweight.DEFAULT` | ثابت |
| `يزدوج_لينيويغت_بيبلوك` | `ezdwg.lineweight.BYBLOCK` | ثابت |
| `يزدوج_لينيويغت_بيلير` | `ezdwg.lineweight.BYLAYER` | ثابت |
