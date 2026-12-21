# مخطط بيانات مشروع الكوميك المصري

## الهدف

المخطط مصمم لثلاث مهام مترابطة:

1. اختيار القالب المناسب لموقف أو خبر.
2. ترتيب القوالب المرشحة من الأنسب إلى الأقل مناسبة.
3. كتابة تعليق مصري جديد داخل القالب مع ملء الخانات المتغيرة.

لذلك لا نضع كل شيء في جدول واحد. عندنا خمسة جداول أساسية وجدول لتوثيق التصنيف والمراجعة.

## الجداول

### ١. جدول القوالب

`templates`

صف واحد لكل قالب فريد. يحتوي على المصدر والتصنيف البصري ووصف المشهد ورد الفعل والمواقف المناسبة وغير المناسبة وحالة الجودة والحقوق والتقسيم.

### ٢. جدول اللوحات

`panels`

صف واحد لكل لوحة داخل القالب. يصف ترتيب اللوحة والشخصيات وتعبير الوجه وحركة الجسم ودور اللوحة في النكتة ومكان كتابة التعليق.

### ٣. جدول الخانات المتغيرة

`slots`

صف واحد لكل عنصر قابل للتغيير، مثل شخص أو مهنة أو مكان أو مبلغ أو فعل أو علاقة. يحدد نوع الخانة وقيودها وأمثلتها واللوحة التي تظهر فيها.

### ٤. جدول أمثلة التعليقات

`caption_examples`

صف واحد لكل تعليق معروف أو مكتوب للقالب. يربط الموقف بالتعليق، ويحفظ التعليق مقسمًا على اللوحات، ومصدره وجودته.

### ٥. جدول أمثلة التدريب

`training_examples`

صف واحد لكل مهمة تدريب. يحتوي على الموقف المدخل والقالب الصحيح والقوالب القريبة غير المناسبة ودرجات الترتيب والتعليق المطلوب.

### ٦. جدول التصنيف والمراجعة

`annotations`

صف واحد لكل عملية تصنيف أو مراجعة. يوضح هل المصدر إنسان أم نموذج، واسم النموذج وإصداره إن وجد، والثقة وحالة الاعتماد.

## الحقول الإلزامية في النسخة الأولى

لا نطلب كل الحقول من أول يوم. الحد الأدنى لاعتماد قالب في النسخة الأولى هو:

`template_id`

`source_image_url`

`local_path`

`initial_category`

`visual_category`

`source_type`

`panel_count`

`scene_description_ar`

`reaction`

`primary_emotion`

`humor_mechanism`

`dialogue_structure`

`suitable_situation_types`

`unsuitable_situation_types`

`text_present`

`watermark_present`

`usable_as_template`

`quality_status`

`rights_status`

`split`

وكل قالب معتمد يحتاج لوحة واحدة على الأقل في جدول اللوحات، وخانة متغيرة واحدة على الأقل أو سببًا صريحًا لعدم وجود خانة.

## قوائم القيم

### التصنيف البصري

`film`

`series`

`play`

`tv_program`

`advertisement`

`foreign_film`

`other_meme`

`unknown`

### نوع المصدر

`film`

`series`

`play`

`tv_program`

`advertisement`

`social_media`

`unknown`

### رد الفعل

`joy`

`laughter`

`shock`

`anger`

`fear`

`sadness`

`embarrassment`

`confusion`

`sarcasm`

`disbelief`

`pride`

`relief`

`disgust`

`threat`

`pleading`

`celebration`

`silence`

`other`

### آلية الفكاهة

`exaggeration`

`contrast`

`surprise`

`misunderstanding`

`wordplay`

`repetition`

`escalation`

`role_reversal`

`failed_expectation`

`self_mockery`

`social_satire`

`awkward_silence`

`visual_reaction`

`other`

### بنية الحوار

`single_caption`

`setup_punchline`

`question_answer`

`claim_denial`

`request_refusal`

`before_after`

`escalation`

`dialogue_exchange`

`silent_reaction`

`narration`

`other`

### أنواع الخانات

`person`

`profession`

`relationship`

`place`

`object`

`amount`

`team`

`organization`

`action`

`event`

`time`

`food`

`subject`

`other`

### حالة الجودة

`keep`

`review`

`reject`

### حالة الحقوق

`research_only`

`permission_granted`

`public_domain`

`open_license`

`unknown`

### تقسيم البيانات

`train`

`validation`

`test`

`unassigned`

## قواعد مهمة

1. التقسيم يكون حسب القالب ومجموعة الصور القريبة، لا حسب صفوف التدريب، حتى لا يتسرب القالب نفسه بين التدريب والاختبار.
2. التصنيف الأولي من عنوان المنشور لا يحل محل التصنيف البصري.
3. كل تصنيف من نموذج يحتاج اسم النموذج وإصداره وثقته وحالة مراجعته.
4. التعليق يحفظ مقسمًا على اللوحات، لا كنص واحد فقط، لأن مكان كل جملة جزء من النكتة.
5. الخانة المتغيرة أوسع من اسم الشخص؛ قد تكون مهنة أو مبلغًا أو فعلًا أو علاقة أو مكانًا.
6. المواقف غير المناسبة مهمة مثل المواقف المناسبة، لأنها تصنع أمثلة سلبية قريبة لتعليم الترتيب.
7. لا ننشر الصور الخام علنًا ما دامت حالة الحقوق بحثية أو غير معروفة.
8. القالب الصامت يوصف برد الفعل والحالة، ولا نجبره على نص أصلي غير موجود.

## العلاقات

`templates.template_id` يرتبط بعدة صفوف في `panels`.

`templates.template_id` يرتبط بعدة صفوف في `slots`.

`templates.template_id` يرتبط بعدة صفوف في `caption_examples`.

`training_examples.positive_template_id` يشير إلى قالب واحد صحيح.

`training_examples.hard_negative_template_ids` يحتوي على قوالب قريبة لكنها غير مناسبة.

`annotations.entity_id` يشير إلى القالب أو اللوحة أو الخانة أو مثال التعليق الذي تم تصنيفه.

## مثال مختصر

قالب من ثلاث لوحات: شخصان يتشاجران، ثم يتصاعد الشجار، ثم يتحول إلى حركة مبالغ فيها.

`reaction = anger`

`humor_mechanism = escalation`

`dialogue_structure = claim_denial`

`slots = person, topic`

`caption_pattern = يا {person}، أنا قلت لك {topic} من الأول`

المثال الكامل موجود في ملف المثال المرافق.
