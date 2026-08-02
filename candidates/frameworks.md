# 框架候选 (Framework Extractor 产出)

> 提取自《伤寒论》(倪海厦人纪讲解版), 共 29 条。仅收录"可迁移的思考结构 / 决策流程 / 推理方法"。
> 待阶段 1.5 三重验证去重。

- id: f01
  title: 六经传变定位法
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    阳明证主要的症状是「但热不寒」,进入阳明的时候就看不到寒证了,全部是热证。少阳,就是好像打摆子一样,忽冷忽热,一下冷一下热,这是主证。
  summary: |
    面对外感病,先按六经层次给病定位: 太阳(表,脉浮恶寒)、阳明(但热不寒)、少阳(往来寒热)、
    太阴(腹满食不下)、少阴(脉微细但欲寐)、厥阴(厥热交替)。每条经以一组标志症状锚定层次,
    定位即定治则方向。可迁移为"先分层定位、再按层出方案"的通用决策结构。
  tags: [six-meridian, diagnosis, decision]

- id: f02
  title: 抓主证法
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    主证、兼证同时出现的时候,以「主证」为主就好了。只要有伤寒,表不解,心下有水气,干呕,发热而咳,这些现象「小青龙汤」都可以用。
  summary: |
    症状繁杂时,从全部症状中识别出最能定位病位病性的一组"主证",其余"或然证"一律不作为选方依据;
    主证决定主方,兼证只做加减。可迁移为"面对多信息时先锚定决定性少数特征,再处理次要项"的决策方法。
  tags: [diagnosis, decision, pattern-recognition]

- id: f03
  title: 表里先后判断
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    张仲景立法: 第一原则,有表证时不可攻里。仲景立法,凡表证兼有里证之虚寒者,必先温其里而后攻表,如果里证是实的,就可以先攻表再攻里。
  summary: |
    表证与里证并存时的处理顺序: 有表证绝不先攻里; 里虚寒者先温里后攻表, 里实者可先解表再攻里。
    先判断"表里同病时的优先级",再决定动作顺序。可迁移为"冲突目标下先判虚实,再定先后"的排序框架。
  tags: [decision, treatment-order, exterior-interior]

- id: f04
  title: 汗吐下三法定位
  type: framework
  source_chapter: 辨太阳病脉证并治法下
  source_quote: |
    内经的原意,病在胸膈以上采吐法,病在中焦采和解,病在下焦采攻下的方法把它清掉。
  summary: |
    病邪所在的位置决定出路: 在表(上)用汗法、在胸膈用吐法、在中焦用和解、在下焦用攻下。
    不按病邪位置选治法就会"开门方向错误"。可迁移为"先确定问题所在层位,再选最短出口"的推理方法。
  tags: [decision, treatment, positioning]

- id: f05
  title: 脉证合参法
  type: framework
  source_chapter: 辨厥阴病脉证并治
  source_quote: |
    病人在虚寒的时候,摸病人是冰冷,且病人的脉很弱很细,代表脉证相符,没有危险,如果病人一点元气都没有,摸到病人的脉很大很壮,就不好了。
  summary: |
    脉象与症状必须互相印证: 症状重而脉弱、症状轻而脉大壮,即"脉证不合",是危险信号,提示判断需重来。
    可迁移为"多源信号交叉验证,不一致时优先怀疑自己的结论"的验证性推理方法。
  tags: [pulse, diagnosis, cross-validation]

- id: f06
  title: 误治救逆法
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    此为坏病,桂枝汤就没用了,这时候要看它的脉证,到底有什么问题,要做到「知犯何逆,随证治之」。
  summary: |
    治疗动作出错(误汗误下误吐)后,不执着原方案,而是按新出现的症状群重新辨证选救逆方,
    如误汗后按甘草干姜汤→芍药甘草汤→调胃承气汤的阶梯挽回。可迁移为"错误发生后先按当前事实重定位,而非修补原方案"的复盘-救逆流程。
  tags: [recovery, decision, re-diagnosis]

- id: f07
  title: 太阳中风伤寒分流法
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    桂枝汤最明显的表证就是有汗,代表皮肤毛孔没病的,是滤过性病毒在肌肉里,桂枝汤是解肌的。如果滤过性病毒在皮肤毛孔,皮肤毛孔就封闭起来了。
  summary: |
    同一病位(太阳表)内,先看"有汗/无汗"这一个开关: 有汗恶风→桂枝汤(解肌), 无汗恶寒身痛→麻黄汤(发表)。
    病位相同但机制不同,治法分叉。可迁移为"同层问题内用单一关键特征二分,再选对应方案"的分支决策。
  tags: [decision, taiyang, differentiation]

- id: f08
  title: 阳明经热腑热分流法
  type: framework
  source_chapter: 辨阳明病脉证并治
  source_quote: |
    阳明热在张仲景把它分两个,第一经热,经讲的是血脉神经,热在血脉神经里面,第二腑热,肠子里面堵到的热。腑热用的是「承气汤」,经热用的是「白虎汤」,阳明证只有这两个处方。
  summary: |
    同一病位(阳明)内再分两个层次: 热在血脉经络→白虎汤, 热在肠腑燥结→承气汤;
    鉴别支点是"大便是否堵、燥屎是否成实"。可迁移为"大分类定方向后,在同一层内继续二分细分"的树状决策。
  tags: [yangming, decision, differentiation]

- id: f09
  title: 三承气汤鉴别法
  type: framework
  source_chapter: 辨阳明病脉证并治
  source_quote: |
    调胃承气汤的症状是实而不满,里面有堵到但是没有胀满的感觉。小承气汤的症状是小腹胀满,是没有结硬块的少腹胀满,大承气汤的症状是满而实。
  summary: |
    同为攻下,按"实/满"两轴与腹部位置细分: 实而不满(中脘建里一带)→调胃承气, 满而不实(小腹中极关元)→小承气,
    满而实(天枢压痛点)→大承气。可迁移为"同一动作族内,用两个正交维度(性质+位置)精确选型"的分类方法。
  tags: [yangming, abdomen, decision]

- id: f10
  title: 攻下时机验证法
  type: framework
  source_chapter: 辨阳明病脉证并治
  source_quote: |
    若不大便六七日,恐有燥屎,欲知之法,少与小承气汤,汤入腹中,转矢气者,此有燥屎,乃可攻之,若不转矢气者,此但后必溏,不可攻之。
  summary: |
    不确定里实是否成熟时,用小剂量试探性给药,以身体反馈(是否放屁)作为"可攻/不可攻"的判定信号,
    反馈不符则放弃。可迁移为"高风险动作前先做小剂量实验验证条件是否成立"的验证式决策。
  tags: [decision, validation, yangming]

- id: f11
  title: 单问收敛法
  type: framework
  source_chapter: 辨太阳病脉证并治法中
  source_quote: |
    这条辩讲病刚好介在阳明和太阳之间,无法分辩,就问病人大便正不正常?如果还很正常,代表病还在表,先解表再攻里。
  summary: |
    两个候选判断僵持不下时,设计一个高分辨率的单一问题(大便、小便、口渴、能否进食)一次收敛;
    答案直接切开两个分支。可迁移为"歧义时先构造判别性问题,而非罗列更多信息"的提问设计方法。
  tags: [diagnosis, questioning, decision]

- id: f12
  title: 寒热真假鉴别法
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    此条就是中医在辨症「寒」与「热」,如果摸病人,身体很烫,病人还要穿衣服,皮肤寒在骨髓,这是真寒假热,表面上是热,其实里面是寒。
  summary: |
    表面寒热可造假象: 身热反欲近衣→真寒假热, 身寒反不欲近衣→真热假寒; 再用面色、口鼻气、
    舌形、脉象、按胸腹五点交叉复核。可迁移为"表象与内在不一致时,用多个独立指标判定本质"的鉴别推理。
  tags: [cold-heat, diagnosis, cross-validation]

- id: f13
  title: 腹诊虚实判断法
  type: framework
  source_chapter: 辨太阴病脉证并治
  source_quote: |
    如果是实痛,查到大便堵到才会攻实,拒按就是实,如果是虚痛,就补虚,喜按就是虚。
  summary: |
    虚实难辨时用按压反应做开关: 按之更痛(拒按)→实,可攻; 按之舒服(喜按)→虚,当补。
    一个动作即可定补泻方向。可迁移为"用最廉价的接触测试区分两类状态"的快速鉴别法。
  tags: [abdomen, deficiency-excess, diagnosis]

- id: f14
  title: 渴与小便鉴别水热法
  type: framework
  source_chapter: 辨太阳病脉证并治法中
  source_quote: |
    在病人感觉很渴而且脉浮的时候,就要想到「五苓散」,如果渴而且壮热那是白虎汤证,平常看到渴很容易误解为阳明证;不渴而心下悸,中焦有饮会动悸的,时候用茯苓。
  summary: |
    同见"渴"时,以是否壮热、小便是否不利、心下是否动悸区分五苓散(水停)、白虎汤(热盛津伤)、
    茯苓甘草汤(水饮); 白虎加人参汤证的特征是"喝一碗水小便一碗"。可迁移为"同名症状下按伴随特征拆成多个子型"的细分鉴别。
  tags: [thirst, urine, differentiation]

- id: f15
  title: 小便通利分流法
  type: framework
  source_chapter: 辨太阳病脉证并治法下
  source_quote: |
    看病人小便利不利,就知道瘀在哪?如果小便不利,是瘀在膀胱。若小便自利者,不能发黄,这代表这黄有地方泄去。
  summary: |
    "小便利否"是一个全局判断支点: 小便利→病不在里仍在表(或热有出路不发黄), 小便不利→水湿瘀热堵在里。
    同一问题先查小便,一票切开多个分支。可迁移为"找一个全局状态变量作为多分支判定的根节点"的决策树设计。
  tags: [urine, diagnosis, decision]

- id: f16
  title: 瘀血排查定位法
  type: framework
  source_chapter: 辨阳明病脉证并治
  source_quote: |
    其人善忘者,必有蓄血,矢虽鞕,大便反易,其色必黑。舌上有青紫色的,三阴交穴压痛、舌苔齿痕明显,都可以用来诊断是否内有瘀血。
  summary: |
    久病不愈或行为异常时先排查瘀血: 善忘、大便虽硬反易且色黑、舌青紫、三阴交压痛、齿痕舌等征象;
    再按部位分太阳蓄血(桃核承气汤)与阳明蓄血(抵当汤)。可迁移为"疑难问题时先跑一遍隐蔽病因排查清单,再定位分层"的排查流程。
  tags: [blood-stasis, diagnosis, checklist]

- id: f17
  title: 发汗可行性评估法
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    咽喉干燥者,不可发汗。淋家不可发汗,发汗必便血。疮家虽身疼痛,不可发汗。衄家不可发汗。亡血家,不可发汗,发汗则寒栗而振。
  summary: |
    用汗法前先评估"津液阴血是否足以承受消耗": 咽喉干、淋家、疮家、衄家、亡血家、尺脉迟者均不可发汗。
    可迁移为"执行消耗性动作前,先查对方的资源余量是否允许"的前置条件检查。
  tags: [precondition, safety, decision]

- id: f18
  title: 三阴不可发汗判断法
  type: framework
  source_chapter: 辨少阴病脉证并治
  source_quote: |
    少阴病,脉细沉数,病为在里,不可发汗。这条就讲少阴病不可汗。少阴病,脉微,不可发汗,亡阳故也。
  summary: |
    病已入里(少阴等阴证)时,表证样的发热常是假象,再发汗会亡阳;
    判断支点是脉微细沉、但欲寐等里虚证据。可迁移为"当问题的层级已改变时,旧层的解法必须作废"的层级判断。
  tags: [shaoyin, safety, hierarchy]

- id: f19
  title: 三阳合病先解表或先和解法
  type: framework
  source_chapter: 辨阳明病脉证并治
  source_quote: |
    只要是阳明证兼有太阳少阳热,绝对不可以用阳明攻下,阳明还没有结实,先解太阳或先解少阳。
  summary: |
    多经同病时,不因其中一证的诱惑而使用该证的峻法,必须先解除仍在表的太阳或半表半里的少阳,
    确认里实成熟后才攻下。可迁移为"多目标叠加时,先处理仍活跃的外围目标,再处理深层目标"的优先级排序。
  tags: [treatment-order, shaoyang, decision]

- id: f20
  title: 胃气存亡预后判断法
  type: framework
  source_chapter: 辨少阴病脉证并治
  source_quote: |
    如果手足温的,代表胃气还在,脾胃主四肢,就有救。食以「素饼」,微发热者,知胃气尚在,必愈。
  summary: |
    判断生死预后先看"胃气"这一根基: 手足温、脉一息四至、能食且食后微热,均代表胃气尚存;
    对疑似回光返照者,用"喂食试探+观察反应"验证。可迁移为"评估系统存亡时,先测核心供能器官是否仍在运转"的预后框架。
  tags: [prognosis, stomach-qi, validation]

- id: f21
  title: 剂型煎煮决策法
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    煮汤也有技巧,大火煮取其「气」,小火煮取其「质」,发表的药汤要用大火煮,攻里的药、温里的药用小火煮。
  summary: |
    剂型与火候按目的选择: 汤者荡也(迅捷涤荡), 散者缓也(久病游走), 丸者缓力专一(定点攻坚);
    发表取"气"用大火, 攻里温里取"质"用小火, 大承气必取味不取气。可迁移为"按交付速度与作用深度选工具形态"的方案设计。
  tags: [formulation, decision, delivery]

- id: f22
  title: 药后反馈调整法
  type: framework
  source_chapter: 辨太阳病脉证并治法上
  source_quote: |
    若一服汗出,病差,停后服,不必尽剂。若不汗,更服。若汗不出,乃服至二三剂。
  summary: |
    治疗按"给药→观察单一指标(汗出/矢气/渴)→决定停、加量或换方"的闭环推进;
    指标达成即停, 未达成按既定节奏递进。可迁移为"小步给药、按可观测信号调整剂量"的反馈控制方法。
  tags: [feedback-loop, dosing, decision]

- id: f23
  title: 同证同治锚定法
  type: framework
  source_chapter: 辨少阳病脉证并治
  source_quote: |
    只要看到小柴胡汤的主证,就可以用小柴胡汤,我们不管西医的病名是肾脏病或是其它病名。
  summary: |
    以证候群(症状组合)为处方锚点,不以西医病名为依据; 同证即同方, 病名只是标签。
    可迁移为"用现象结构而非分类标签做决策锚点"的去标签化推理方法。
  tags: [pattern-recognition, decision, anti-label]

- id: f24
  title: 厥阴寒热进退评估法
  type: framework
  source_chapter: 辨厥阴病脉证并治
  source_quote: |
    病人发热的时间比手脚冰冷的时间多,代表病人的体能很强。如果冷的时间比较多,热的时间比较少,冷的时间越来越延长,这病越来越重;寒多热少,阳气退,故为进也。
  summary: |
    在寒热交替的危候中,把"热时:寒时"的比例当作战况指标: 热多寒少→正胜邪退、病将愈;
    寒多热少且寒期延长→邪进正衰、病在加深。可迁移为"用两股力量的时间占比而非瞬时强弱判断趋势"的趋势评估法。
  tags: [prognosis, jueyin, trend-analysis]

- id: f25
  title: 相似证鉴别法
  type: framework
  source_chapter: 辨厥阴病脉证并治
  source_quote: |
    脏厥和蛔厥的不一样,蛔厥者,其人常自吐蛔,病者静,而复时烦,有的时候静,有的时候烦躁,此为蛔厥。
  summary: |
    两个表象相似的证(脏厥vs蛔厥),靠"波动模式"区分: 持续烦躁vs静躁交替、是否吐蛔;
    找到最可靠的一个差异特征即可分型。可迁移为"相似对象鉴别时,寻找时相/触发条件等动态差异而非静态差异"的鉴别方法。
  tags: [differentiation, jueyin, pattern-recognition]

- id: f26
  title: 水气三焦定位法
  type: framework
  source_chapter: 辨厥阴病脉证并治
  source_quote: |
    要先治水,中焦的水最好的药就是茯苓,下焦的水用猪苓,上焦的水就用半夏,胸腔用十枣汤。
  summary: |
    同一病理产物(水饮)按所在层位选不同出口与药: 上焦半夏、中焦茯苓、下焦猪苓、胸腔十枣汤;
    水在表先发汗、积重再逐级升级。可迁移为"同一问题先定位层位,再按层选最短路去除"的分层处理法。
  tags: [water-retention, positioning, decision]

- id: f27
  title: 急下存阴时机判断法
  type: framework
  source_chapter: 辨少阴病脉证并治
  source_quote: |
    少阴病,得之二三日,口燥咽干者,急下之。从少阴证转成阳明证的现象,这是好的现象,这时候赶快把它去掉。
  summary: |
    虚证向实证转化(少阴转阳明)时,抓住"口燥咽干、自利清水色纯青、心下痛"等津液将竭信号,立即攻下以保存阴液,
    即使来自虚证也按实证处置。可迁移为"当损失速度大于恢复速度时,优先止损而非保守"的紧急决策。
  tags: [urgency, decision, yangming]

- id: f28
  title: 寒证阶梯选方法
  type: framework
  source_chapter: 辨阳明病脉证并治
  source_quote: |
    有三个方子,第一、里寒重,里寒最重的时候用「四逆汤」,寒就是不动了。第二,寒稍轻的用「理中汤」;第三、更浅的就是吴茱萸汤。
  summary: |
    同一性质的问题(里寒)按严重程度排成阶梯: 最重四逆汤、次之理中汤、更浅吴茱萸汤;
    由轻到重逐级匹配, 不越级、不降级。可迁移为"同质问题按强度分档,建立阶梯化方案库"的分级处理法。
  tags: [cold, ladder, decision]

- id: f29
  title: 少腹痛四分类法
  type: framework
  source_chapter: 辨厥阴病脉证并治
  source_quote: |
    一:水结膀胱,少腹痛,最明显的状况是小便不利,这时候用五苓散。二:血结膀胱,少腹痛,小便不利,用桃核承气。四:冷结膀胱,也是少腹痛,小便色白,用真武汤。
  summary: |
    同一症状(少腹痛+小腹满)按病因拆成水结、血结、热结、冷结四类, 用小便颜色与按压、兼证区分;
    先列全可能分支, 再用判别点逐一切入。可迁移为"同一表象先穷举病因分支,再用判别特征归入唯一类"的分类推理。
  tags: [abdomen, differentiation, classification]
