汉化搬运自[SPL官方](https://github.com/NightmareXIV/Splatoon)

**这是国服用的**,国际服可能丢字库,建议去官方下载原版

## >>> P5S >>>

**分散-诱导-44分摊 (猛毒风暴)**
```
~Lv2~{"Name":"P5S 猛毒风暴 - 分散","Group":"P5S","ZoneLockH":[1082],"DCond":5,"ElementsL":[{"Name":"Self","type":1,"radius":5.2,"color":1342239231,"refActorType":1,"Filled":true},{"Name":"Other","type":1,"radius":5.2,"color":4278252031,"thicc":5.0,"refActorPlaceholder":["<2>","<3>","<4>","<5>","<6>","<7>","<8>"],"refActorComparisonType":5}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":8.9,"Match":"(11440>30486)"}],"MaxDistance":5.2,"UseDistanceLimit":true,"DistanceLimitType":1}
```
```
~Lv2~{"Name":"P5S 猛毒风暴 - 诱导","Group":"P5S","ZoneLockH":[1082],"DCond":5,"ElementsL":[{"Name":"Self","type":1,"radius":0.0,"color":1342239231,"overlayBGColor":4278190080,"overlayTextColor":4278190335,"overlayVOffset":2.0,"thicc":0.0,"overlayText":"诱导黄圈","refActorType":1}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":2.9,"Match":"(11440>30486)","MatchDelay":8.9}]}
```
```
~Lv2~{"Name":"P5S 猛毒风暴 - 分摊","Group":"P5S","ZoneLockH":[1082],"DCond":5,"ElementsL":[{"Name":"Self","type":1,"radius":4.8,"Donut":10.0,"color":1358167808,"overlayBGColor":4278190080,"overlayTextColor":3371433728,"overlayVOffset":2.0,"thicc":3.0,"overlayText":"分摊","FillStep":1.0,"refActorType":1},{"Name":"填你那组治疗名字","type":1,"radius":0.0,"color":4278255376,"thicc":5.0,"refActorName":"填这","onlyTargetable":true,"tether":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":6.0,"Match":"(11440>30486)","MatchDelay":11.9}]}
```

***

**44分摊-诱导-分散 (猛毒喷涌)**
```
~Lv2~{"Name":"P5S 猛毒喷涌 - 分摊","Group":"P5S","ZoneLockH":[1082],"DCond":5,"ElementsL":[{"Name":"Self","type":1,"radius":4.8,"Donut":10.0,"color":1358167808,"overlayBGColor":4278190080,"overlayTextColor":3371433728,"overlayVOffset":2.0,"thicc":3.0,"overlayText":"分摊","FillStep":1.0,"refActorType":1},{"Name":"填你那组治疗名字","type":1,"radius":0.0,"color":4278255376,"thicc":5.0,"refActorName":"填这","onlyTargetable":true,"tether":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":8.9,"Match":"(11440>30487)"}]}
```
```
~Lv2~{"Name":"P5S 猛毒喷涌 - 诱导","Group":"P5S","ZoneLockH":[1082],"DCond":5,"ElementsL":[{"Name":"Self","type":1,"radius":0.0,"color":1342239231,"overlayBGColor":4278190080,"overlayTextColor":4278190335,"overlayVOffset":2.0,"thicc":0.0,"overlayText":"诱导黄圈","refActorType":1}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":2.9,"Match":"(11440>30487)","MatchDelay":8.9}]}
```
```
~Lv2~{"Name":"P5S 猛毒喷涌 - 分散","Group":"P5S","ZoneLockH":[1082],"DCond":5,"ElementsL":[{"Name":"Self","type":1,"radius":5.2,"color":1342239231,"refActorType":1,"Filled":true},{"Name":"Other","type":1,"radius":5.2,"color":4278252031,"thicc":5.0,"refActorPlaceholder":["<2>","<3>","<4>","<5>","<6>","<7>","<8>"],"refActorComparisonType":5}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":6.0,"Match":"(11440>30487)","MatchDelay":11.9}],"MaxDistance":5.2,"UseDistanceLimit":true,"DistanceLimitType":1}
```

***

**先抓还是先扫尾**
```
~Lv2~{"Name":"P5S 先抓还是先扫尾","Group":"P5S","ZoneLockH":[1082],"ElementsL":[{"Name":"扫尾","type":3,"refY":-30.0,"radius":30.0,"color":1677721855,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31244],"refActorUseCastTime":true,"refActorCastTimeMax":6.3,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyUnTargetable":true},{"Name":"抓","type":3,"refY":30.0,"radius":30.0,"color":1677721855,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[30479],"refActorUseCastTime":true,"refActorCastTimeMax":9.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyUnTargetable":true},{"Name":"Tail (post-cast)","type":3,"refY":30.0,"radius":30.0,"color":1677721855,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31244],"refActorUseCastTime":true,"refActorCastTimeMin":6.3,"refActorCastTimeMax":11.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyUnTargetable":true},{"Name":"Claw (post-cast)","type":3,"refY":-30.0,"radius":30.0,"color":1677721855,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[30479],"refActorUseCastTime":true,"refActorCastTimeMin":9.0,"refActorCastTimeMax":11.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyUnTargetable":true}]}
```

***

**角落全场顺劈**
```
~Lv2~{"Name":"P5S 顺劈还是蓄力","Group":"P5S","ZoneLockH":[1082],"ElementsL":[{"Name":"顺劈","type":3,"refY":40.0,"radius":30.0,"color":1358951168,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[30458],"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true}]}
```

***

**半场冲锋带击退**
```
~Lv2~{"Name":"P5S 半场冲锋带击退","Group":"P5S","ZoneLockH":[1082],"ElementsL":[{"Name":"冲锋半场","type":3,"refY":21.0,"radius":21.0,"color":1358951168,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[30491],"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true}]}
```

***

**预览下一步跳哪**
```
~Lv2~{"Name":"P5S 往哪跳","Group":"P5S","ZoneLockH":[1082],"ElementsL":[{"Name":"","type":1,"radius":12.0,"color":1342177535,"overlayBGColor":4278190080,"overlayTextColor":4294967295,"overlayPlaceholders":true,"thicc":5.0,"refActorModelID":3668,"refActorObjectLife":true,"refActorLifetimeMin":4.5,"refActorLifetimeMax":13.2,"refActorComparisonType":1,"onlyVisible":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":94.0,"DistanceSourceY":90.0,"DistanceSourceZ":-300.0,"DistanceMax":0.05},{"Name":"","type":1,"radius":12.0,"color":1342177535,"overlayBGColor":4278190080,"overlayTextColor":4294967295,"overlayPlaceholders":true,"thicc":5.0,"refActorModelID":3668,"refActorObjectLife":true,"refActorLifetimeMin":4.5,"refActorLifetimeMax":13.2,"refActorComparisonType":1,"onlyVisible":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":90.0,"DistanceSourceY":94.0,"DistanceSourceZ":-300.0,"DistanceMax":0.05},{"Name":"","type":1,"radius":12.0,"color":1342177535,"overlayBGColor":4278190080,"overlayTextColor":4294967295,"overlayPlaceholders":true,"thicc":5.0,"refActorModelID":3668,"refActorObjectLife":true,"refActorLifetimeMin":4.5,"refActorLifetimeMax":13.2,"refActorComparisonType":1,"onlyVisible":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":94.0,"DistanceSourceY":110.0,"DistanceSourceZ":-300.0,"DistanceMax":0.05},{"Name":"","type":1,"radius":12.0,"color":1342177535,"overlayBGColor":4278190080,"overlayTextColor":4294967295,"overlayPlaceholders":true,"thicc":5.0,"refActorModelID":3668,"refActorObjectLife":true,"refActorLifetimeMin":4.5,"refActorLifetimeMax":13.2,"refActorComparisonType":1,"onlyVisible":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":90.0,"DistanceSourceY":106.0,"DistanceSourceZ":-300.0,"DistanceMax":0.05},{"Name":"","type":1,"radius":12.0,"color":1342177535,"overlayBGColor":4278190080,"overlayTextColor":4294967295,"overlayPlaceholders":true,"thicc":5.0,"refActorModelID":3668,"refActorObjectLife":true,"refActorLifetimeMin":4.5,"refActorLifetimeMax":13.2,"refActorComparisonType":1,"onlyVisible":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":110.0,"DistanceSourceY":94.0,"DistanceSourceZ":-300.0,"DistanceMax":0.05},{"Name":"","type":1,"radius":12.0,"color":1342177535,"overlayBGColor":4278190080,"overlayTextColor":4294967295,"overlayPlaceholders":true,"thicc":5.0,"refActorModelID":3668,"refActorObjectLife":true,"refActorLifetimeMin":4.5,"refActorLifetimeMax":13.2,"refActorComparisonType":1,"onlyVisible":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":106.0,"DistanceSourceY":90.0,"DistanceSourceZ":-300.0,"DistanceMax":0.05},{"Name":"","type":1,"radius":12.0,"color":1342177535,"overlayBGColor":4278190080,"overlayTextColor":4294967295,"overlayPlaceholders":true,"thicc":5.0,"refActorModelID":3668,"refActorObjectLife":true,"refActorLifetimeMin":4.5,"refActorLifetimeMax":13.2,"refActorComparisonType":1,"onlyVisible":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":110.0,"DistanceSourceY":106.0,"DistanceSourceZ":-300.0,"DistanceMax":0.05},{"Name":"","type":1,"radius":12.0,"color":1342177535,"overlayBGColor":4278190080,"overlayTextColor":4294967295,"overlayPlaceholders":true,"thicc":5.0,"refActorModelID":3668,"refActorObjectLife":true,"refActorLifetimeMin":4.5,"refActorLifetimeMax":13.2,"refActorComparisonType":1,"onlyVisible":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":106.0,"DistanceSourceY":110.0,"DistanceSourceZ":-300.0,"DistanceMax":0.05}],"Freezing":true,"FreezeFor":12.7,"IntervalBetweenFreezes":0.8,"FreezeDisplayDelay":11.2}
```

***

**四分场地AOE**
```
~Lv2~{"Name":"P5S 四分场地AOE","Group":"P5S","ZoneLockH":[1082],"ElementsL":[{"Name":"","type":3,"refY":-12.0,"offY":1.0,"radius":4.0,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"DistanceSourceX":100.0,"DistanceSourceY":100.0,"DistanceSourceZ":-300.0,"DistanceMin":17.0,"DistanceMax":20.0},{"Name":"Pretty-1","type":3,"refX":3.5,"refY":-14.0,"offX":3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":114.10217,"DistanceSourceY":88.75328,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-2","type":3,"refX":3.5,"refY":-14.0,"offX":3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":86.35947,"DistanceSourceY":95.56465,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-3","type":3,"refX":3.5,"refY":-14.0,"offX":3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":113.751114,"DistanceSourceY":104.432785,"DistanceSourceZ":-300.00003,"DistanceMax":1.0},{"Name":"Pretty-4","type":3,"refX":3.5,"refY":-14.0,"offX":3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":98.9778,"DistanceSourceY":88.41148,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-5","type":3,"refX":-3.5,"refY":-14.0,"offX":-3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":113.49991,"DistanceSourceY":111.027985,"DistanceSourceZ":-300.00003,"DistanceMax":1.0},{"Name":"Pretty-6","type":3,"refX":3.5,"refY":-14.0,"offX":3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":85.79162,"DistanceSourceY":111.089355,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-7","type":3,"refX":-3.5,"refY":-14.0,"offX":-3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":86.72189,"DistanceSourceY":104.03763,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-8","type":3,"refX":-3.5,"refY":-14.0,"offX":-3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":86.43991,"DistanceSourceY":88.68765,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-9","type":3,"refX":-3.5,"refY":-14.0,"offX":-3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":114.07753,"DistanceSourceY":96.58953,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-10","type":3,"refX":-3.5,"refY":-14.0,"offX":-3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":98.11602,"DistanceSourceY":111.26121,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-11","type":3,"refX":-3.5,"refY":-14.0,"offX":-3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":101.3986,"DistanceSourceY":89.175575,"DistanceSourceZ":-300.0,"DistanceMax":1.0},{"Name":"Pretty-12","type":3,"refX":3.5,"refY":-14.0,"offX":3.5,"offY":1.0,"radius":7.5,"refActorNPCNameID":11440,"refActorRequireCast":true,"refActorCastId":[31231],"refActorUseCastTime":true,"refActorCastTimeMin":6.8,"refActorCastTimeMax":9.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":100.73954,"DistanceSourceY":111.01408,"DistanceSourceZ":-300.0,"DistanceMax":1.0}]}
```

***

## >>> P6S >>>

**左右顺劈还是先前后顺劈**
```
~Lv2~{"Name":"P6S 先左右还是先前后","Group":"P6S","ZoneLockH":[1084],"ElementsL":[{"Name":"Left/Right Cast","type":4,"radius":30.0,"coneAngleMin":-46,"coneAngleMax":46,"refActorNPCNameID":11381,"refActorRequireCast":true,"refActorCastId":[30851],"refActorUseCastTime":true,"refActorCastTimeMax":4.8,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"AdditionalRotation":1.5707964,"Filled":true},{"Name":"Left/Right Cast","type":4,"radius":30.0,"coneAngleMin":-46,"coneAngleMax":46,"refActorNPCNameID":11381,"refActorRequireCast":true,"refActorCastId":[30851],"refActorUseCastTime":true,"refActorCastTimeMax":4.8,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"AdditionalRotation":4.712389,"Filled":true},{"Name":"Left/Right Overcast","type":4,"radius":30.0,"coneAngleMin":-46,"coneAngleMax":46,"refActorNPCNameID":11381,"refActorRequireCast":true,"refActorCastId":[30851],"refActorUseCastTime":true,"refActorCastTimeMin":4.8,"refActorCastTimeMax":9.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"Filled":true},{"Name":"Left/Right Overcast","type":4,"radius":30.0,"coneAngleMin":-46,"coneAngleMax":46,"refActorNPCNameID":11381,"refActorRequireCast":true,"refActorCastId":[30851],"refActorUseCastTime":true,"refActorCastTimeMin":4.8,"refActorCastTimeMax":9.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"AdditionalRotation":3.1415927,"Filled":true},{"Name":"Back/Front Cast","type":4,"radius":30.0,"coneAngleMin":-46,"coneAngleMax":46,"refActorNPCNameID":11381,"refActorRequireCast":true,"refActorCastId":[30849],"refActorUseCastTime":true,"refActorCastTimeMax":4.8,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"Filled":true},{"Name":"Back/Front Cast","type":4,"radius":30.0,"coneAngleMin":-46,"coneAngleMax":46,"refActorNPCNameID":11381,"refActorRequireCast":true,"refActorCastId":[30849],"refActorUseCastTime":true,"refActorCastTimeMax":4.8,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"AdditionalRotation":3.1415927,"Filled":true},{"Name":"Back/Front Overcast","type":4,"radius":30.0,"coneAngleMin":-46,"coneAngleMax":46,"refActorNPCNameID":11381,"refActorRequireCast":true,"refActorCastId":[30849],"refActorUseCastTime":true,"refActorCastTimeMin":4.8,"refActorCastTimeMax":9.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"AdditionalRotation":1.5707964,"Filled":true},{"Name":"Back/Front Overcast","type":4,"radius":30.0,"coneAngleMin":-46,"coneAngleMax":46,"refActorNPCNameID":11381,"refActorRequireCast":true,"refActorCastId":[30849],"refActorUseCastTime":true,"refActorCastTimeMin":4.8,"refActorCastTimeMax":9.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"AdditionalRotation":4.712389,"Filled":true}]}
```

***

**寄生buff提醒器**
```
~Lv2~{"Name":"P6S 寄生buff","Group":"P6S","ZoneLockH":[1084],"ElementsL":[{"Name":"翅膀","type":4,"radius":40.0,"coneAngleMin":-16,"coneAngleMax":16,"color":1677721855,"refActorRequireBuff":true,"refActorBuffId":[3315],"refActorUseBuffTime":true,"refActorBuffTimeMax":8.0,"refActorType":1,"includeRotation":true,"AdditionalRotation":3.1415927,"Filled":true},{"Name":"Others wing","type":4,"radius":40.0,"coneAngleMin":-16,"coneAngleMax":16,"color":3372155112,"refActorPlaceholder":["<2>","<3>","<4>","<5>","<6>","<7>","<8>"],"refActorRequireBuff":true,"refActorBuffId":[3315],"refActorUseBuffTime":true,"refActorBuffTimeMax":8.0,"FillStep":2.0,"refActorComparisonType":5,"includeRotation":true,"AdditionalRotation":3.1415927,"Filled":true},{"Name":"蛇头","type":4,"radius":40.0,"coneAngleMin":-16,"coneAngleMax":16,"color":1677721855,"refActorRequireBuff":true,"refActorBuffId":[3400],"refActorUseBuffTime":true,"refActorBuffTimeMax":8.0,"refActorType":1,"includeRotation":true,"Filled":true},{"Name":"Others snake","type":4,"radius":40.0,"coneAngleMin":-16,"coneAngleMax":16,"color":3372155114,"refActorPlaceholder":["<2>","<3>","<4>","<5>","<6>","<7>","<8>"],"refActorRequireBuff":true,"refActorBuffId":[3400],"refActorUseBuffTime":true,"refActorBuffTimeMax":8.0,"FillStep":2.0,"refActorComparisonType":5,"includeRotation":true,"Filled":true}]}
```

***

**月环钢铁小助手**
```
~Lv2~{"Name":"P6S 钢铁月环","Group":"P6S","ZoneLockH":[1084],"ElementsL":[{"Name":"钢铁1","type":1,"radius":15.0,"overlayText":"钢铁","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_AE_0a1.avfx","refActorVFXMax":10000},{"Name":"钢铁2","type":1,"radius":15.0,"overlayText":"钢铁","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_donutA_0a1.avfx","refActorVFXMax":10000},{"Name":"钢铁3","type":1,"radius":15.0,"overlayText":"钢铁","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_shartA_0a1.avfx","refActorVFXMax":10000},{"Name":"月环1","type":1,"radius":6.0,"Donut":8.5,"overlayText":"月环","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_shar_0a1.avfx","refActorVFXMax":10000},{"Name":"月环2","type":1,"radius":6.0,"Donut":8.5,"overlayText":"月环","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_AEtd_0a1.avfx","refActorVFXMax":10000},{"Name":"月环3","type":1,"radius":6.0,"Donut":8.5,"overlayText":"月环","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_donu_0a1.avfx","refActorVFXMax":10000},{"Name":"分摊1","type":1,"radius":6.0,"color":2465566191,"overlayText":"分摊","refActorComparisonType":7,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_shar_0a1.avfx","refActorVFXMax":10000},{"Name":"分摊2","type":1,"radius":6.0,"color":2465566191,"overlayText":"分摊","refActorComparisonType":7,"includeHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_AEts_0a1.avfx","refActorVFXMax":10000}]}
```

***

**麻将1-8**
```
~Lv2~{"Name":"P6S 麻将1-8","Group":"P6S","ZoneLockH":[1084],"DCond":5,"ElementsL":[{"Name":"1","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"1","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a1t.avfx","refActorVFXMax":26000},{"Name":"2","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"2","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a2t.avfx","refActorVFXMax":26000},{"Name":"3","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"3","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a3t.avfx","refActorVFXMax":26000},{"Name":"4","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"4","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a4t.avfx","refActorVFXMax":26000},{"Name":"5","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"5","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a5t.avfx","refActorVFXMax":26000},{"Name":"6","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"6","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a6t.avfx","refActorVFXMax":26000},{"Name":"7","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"7","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a7t.avfx","refActorVFXMax":26000},{"Name":"8","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"8","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a8t.avfx","refActorVFXMax":26000}],"UseTriggers":true,"Triggers":[{"Type":2,"Match":"（11381>30820）"}]}
```

***

## >>> P7S >>>

**首个地火安全点**
```
~Lv2~{"Name":"P7S 首个地火安全点","Group":"P7S","ZoneLockH":[1086],"DCond":5,"ElementsL":[{"Name":"","type":3,"refY":40.0,"radius":7.0,"color":1342242303,"refActorNPCNameID":11374,"refActorRequireCast":true,"refActorCastId":[30767],"refActorComparisonType":6,"includeRotation":true}],"UseTriggers":true,"Triggers":[{"TimeBegin":10.0,"Duration":60.0}]}
```

***

**鸟冲锋路径**
```
~Lv2~{"Name":"P7S 鸟冲锋路径","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"","type":3,"refY":50.0,"radius":4.0,"color":1174405375,"refActorNPCNameID":11379,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true}]}
```

***

**AOE在哪个台子**
```
~Lv2~{"Name":"P7S 哪个台子不能站","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"","type":1,"radius":10.0,"color":1006633215,"refActorNPCNameID":11378,"refActorComparisonType":6,"onlyVisible":true,"Filled":true}]}
```

***

**分散BUFF结束前检查是否重叠**
```
~Lv2~{"Name":"P7S 分散警察","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"3397 - spread","type":1,"radius":6.2,"color":1175846656,"overlayBGColor":4278190080,"overlayTextColor":4280024832,"overlayVOffset":2.0,"overlayFScale":2.0,"overlayText":"分散","refActorNameIntl":{"En":"*"},"refActorRequireBuff":true,"refActorBuffId":[3397,3308,3310,3391,3392,3393],"refActorUseBuffTime":true,"refActorBuffTimeMax":8.0,"refActorType":1,"Filled":true}]}
```

***

**高亮显示分散重叠的玩家(DPS专用,无论哪个DPS)**
```
~Lv2~{"Name":"P7S DPS专用显示分散重叠","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"3397 - spread","type":1,"radius":6.2,"color":3355508706,"overlayBGColor":4278190080,"overlayTextColor":4280024832,"overlayVOffset":2.0,"overlayFScale":2.0,"thicc":4.0,"overlayText":"分散","refActorPlaceholder":["<d2>","<d3>","<d4>"],"refActorRequireBuff":true,"refActorBuffId":[3397,3308,3310,3391,3392,3393],"refActorUseBuffTime":true,"refActorBuffTimeMax":6.0,"refActorComparisonType":5}],"MaxDistance":6.2,"UseDistanceLimit":true,"DistanceLimitType":1}
```


**高亮显示分散重叠的玩家(T专用,无论哪个T)**
```
~Lv2~{"Name":"P7S T专用显示分散重叠","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"3397 - spread","type":1,"radius":6.2,"color":3355508706,"overlayBGColor":4278190080,"overlayTextColor":4280024832,"overlayVOffset":2.0,"overlayFScale":2.0,"thicc":4.0,"overlayText":"分散","refActorPlaceholder":["<t2>","<h1>","<h2>"],"refActorRequireBuff":true,"refActorBuffId":[3397,3308,3310,3391,3392,3393],"refActorUseBuffTime":true,"refActorBuffTimeMax":6.0,"refActorComparisonType":5}],"MaxDistance":6.2,"UseDistanceLimit":true,"DistanceLimitType":1}
```


**高亮显示分散重叠的玩家(H专用,无论哪个H)**
```
~Lv2~{"Name":"P7S H专用显示分散重叠","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"3397 - spread","type":1,"radius":6.2,"color":3355508706,"overlayBGColor":4278190080,"overlayTextColor":4280024832,"overlayVOffset":2.0,"overlayFScale":2.0,"thicc":4.0,"overlayText":"分散","refActorPlaceholder":["<t1>","<t2>","<h2>"],"refActorRequireBuff":true,"refActorBuffId":[3397,3308,3310,3391,3392,3393],"refActorUseBuffTime":true,"refActorBuffTimeMax":6.0,"refActorComparisonType":5}],"MaxDistance":6.2,"UseDistanceLimit":true,"DistanceLimitType":1}
```

***

**分摊位置(安全点)**
```
~Lv2~{"Name":"分摊安全点","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"","type":1,"radius":3.0,"color":4294573824,"thicc":5.0,"overlayText":"在这分摊","refActorName":"*","refActorRequireBuff":true,"refActorBuffId":[3311],"refActorUseBuffTime":true,"refActorBuffTimeMax":0.5,"onlyTargetable":true}],"Freezing":true,"FreezeFor":65.0,"IntervalBetweenFreezes":65.0}
```

**其它AOE**
```
~Lv2~{"Name":"P7S 前方砸地板","Group":"P7S","ZoneLockH":[1086,1085],"ElementsL":[{"Name":"","type":1,"offY":18.5,"offZ":-1.0,"radius":20.0,"color":1342177535,"refActorNPCNameID":11374,"refActorRequireCast":true,"refActorCastId":[30753],"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"AdditionalRotation":5.398303,"Filled":true},{"Name":"","type":1,"offY":18.5,"offZ":-1.0,"radius":20.0,"color":1342177535,"refActorNPCNameID":11374,"refActorRequireCast":true,"refActorCastId":[30753],"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"AdditionalRotation":0.884882,"Filled":true}]}
```
```
~Lv2~{"Name":"P7S 树根突刺左","Group":"P7S","ZoneLockH":[1086],"DCond":5,"ElementsL":[{"Name":"左左左","type":2,"refX":81.68074,"refY":82.804276,"offX":105.04228,"offY":124.92065,"radius":12.0,"color":1693776274}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":5.0,"Match":"(11374>30755)"}]}
```
```
~Lv2~{"Name":"P7S 树根突刺右","Group":"P7S","ZoneLockH":[1086],"DCond":5,"ElementsL":[{"Name":"右右右","type":2,"refX":119.07414,"refY":82.98595,"offX":94.3094,"offY":124.40893,"radius":12.0,"color":1693776274}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":5.0,"Match":"(11374>30756)"}]}
```

***

**塔刷哪了**
```
~Lv2~{"Name":"P7S 塔呢","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"Tower","type":1,"radius":5.0,"color":1342177535,"overlayText":"塔","refActorNPCID":2013075,"refActorRequireAllBuffs":true,"refActorRequireBuffsInvert":true,"refActorComparisonType":4,"tether":true,"Filled":true,"LimitDistanceInvert":true,"DistanceSourceX":105.63135,"DistanceSourceY":85.99965,"DistanceSourceZ":-1.9073486E-06}]}
```

***

**一运安全点**
```
~Lv2~{"Name":"P7S 一运安全点","Group":"P7S","ZoneLockH":[1086],"DCond":5,"ElementsL":[{"Name":"Station1","type":1,"offX":11.3,"offY":4.22,"offZ":-1.0,"radius":1.0,"thicc":2.5,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station2","type":1,"offX":19.6,"offY":17.66,"offZ":-1.0,"radius":1.0,"thicc":2.5,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station3","type":1,"offX":7.92,"offY":36.56,"offZ":-1.0,"radius":1.0,"thicc":2.5,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station4","type":1,"offX":-8.38,"offY":34.14,"offZ":-1.0,"radius":1.0,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station5","type":1,"offX":-19.1,"offY":17.74,"offZ":-1.0,"radius":1.0,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station6","type":1,"offX":-12.18,"offY":3.82,"offZ":-1.0,"radius":1.0,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"TimeBegin":0.5,"Duration":25.0,"Match":"(11374>31311)"}]}
```

***

**牛或鸟连线**
```
~Lv2~{"Name":"P7S 牛鸟连线","Group":"P7S","ZoneLockH":[1086],"ElementsL":[{"Name":"Bullish Swipe","type":4,"refY":41.18,"offX":0.12,"offY":0.38,"radius":17.84,"coneAngleMin":-46,"coneAngleMax":48,"color":3369457109,"thicc":0.0,"refActorNPCID":11380,"refActorRequireCast":true,"refActorCastId":[30744],"refActorCastTimeMax":3.1000001,"FillStep":0.763,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"LineAddPlayerHitboxLengthXA":true,"LineAddPlayerHitboxLengthYA":true,"LineAddPlayerHitboxLengthZA":true,"Filled":true},{"Name":"Bullish Slash","type":4,"refY":41.18,"radius":50.0,"coneAngleMin":-20,"coneAngleMax":20,"color":3355443436,"refActorNPCID":11380,"refActorRequireCast":true,"FillStep":50.0,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"LineAddPlayerHitboxLengthXA":true,"LineAddPlayerHitboxLengthYA":true,"LineAddPlayerHitboxLengthZA":true,"Filled":true,"DistanceSourceX":116.65025,"DistanceSourceY":90.95252,"DistanceSourceZ":0.0099983215},{"Name":"fensan","type":1,"radius":2.51,"refActorComparisonType":7,"includeRotation":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_AE_0a1.avfx","refActorVFXMax":13385}],"Phase":1}
```

***

**脑死解法12点(T站一起无敌,AOE平台为12点)提醒**
```
~Lv2~{"Name":"P7S 脑死12点在哪","Group":"P7S","ZoneLockH":[1086],"DCond":5,"ElementsL":[{"Name":"12 oclock （1）","type":1,"radius":2.0,"color":1006633207,"overlayText":"12 oclock","refActorNPCNameID":11378,"refActorComparisonType":6,"onlyVisible":true,"tether":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":99.996,"DistanceSourceY":116.3884,"DistanceSourceZ":0.010002136,"DistanceMax":2.0},{"Name":"12 oclock （2）","type":1,"radius":2.0,"color":1007159536,"overlayText":"12 oclock","refActorNPCNameID":11378,"refActorComparisonType":6,"onlyVisible":true,"tether":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":114.29969,"DistanceSourceY":91.99989,"DistanceSourceZ":0.010000229,"DistanceMax":2.0},{"Name":"12 oclock （3）","type":1,"radius":2.0,"color":1007159536,"overlayText":"12 oclock","refActorNPCNameID":11378,"refActorComparisonType":6,"onlyVisible":true,"tether":true,"Filled":true,"LimitDistance":true,"DistanceSourceX":85.7224,"DistanceSourceY":91.65758,"DistanceSourceZ":0.010002136,"DistanceMax":2.0}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":25.0,"Match":"(11374>31312)","ResetOnTChange":false},{"Type":2,"Duration":25.0,"Match":"(11374>31313)","ResetOnTChange":false}]} 
```

***

## >>> p8s 门神 >>>

**蛇的大钢铁**
```
~Lv2~{"Name":"P8S 蛇的大钢铁","Group":"P8S-1","ZoneLockH":[1088],"ElementsL":[{"Name":"","type":1,"radius":0.2,"color":2348810495,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31052],"refActorUseCastTime":true,"refActorCastTimeMax":11.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeHitbox":true,"onlyTargetable":true,"Filled":true}],"Phase":1}
```

***

**显示蛇鸟地砖AOE**
```
~Lv2~{"Name":"P8S AOE显示统合_1","Group":"P8S-1","ElementsL":[{"Name":"Arena tiles/光劍畫地板","type":3,"refY":-5.0,"offY":5.0,"radius":5.0,"color":1687393270,"thicc":5.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31015],"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"Sunforge (bird 1)去中間(畫圖右)","type":3,"refX":14.0,"refY":20.0,"offX":14.0,"offY":-20.0,"radius":7.0,"color":1683540695,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[30993],"refActorUseCastTime":true,"refActorCastTimeMax":8.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"LineAddHitboxLengthXA":true},{"Name":"Sunforge (bird 2)去中間(畫圖左)","type":3,"refX":-14.0,"refY":20.0,"offX":-14.0,"offY":-20.0,"radius":7.0,"color":1683540695,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[30993],"refActorUseCastTime":true,"refActorCastTimeMax":8.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"LineAddHitboxLengthXA":true},{"Name":"Sunforge (snake)/去兩邊","type":3,"refY":20.0,"offY":-20.0,"radius":7.0,"color":1683540695,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[30992],"refActorUseCastTime":true,"refActorCastTimeMax":8.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true},{"Name":"Creation at command (middle)/分身去兩邊","type":3,"refY":40.0,"radius":7.0,"color":1683540695,"refActorNPCNameID":11405,"refActorRequireCast":true,"refActorCastId":[31058],"refActorUseCastTime":true,"refActorCastTimeMax":8.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"DistanceSourceX":101.73789,"DistanceSourceY":113.62963},{"Name":"Creation at command (sides)/分身去中間","type":3,"refY":7.0,"offY":20.0,"radius":40.0,"color":1683540695,"refActorNPCNameID":11405,"refActorRequireCast":true,"refActorCastId":[31059],"refActorUseCastTime":true,"refActorCastTimeMax":8.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"DistanceSourceX":101.73789,"DistanceSourceY":113.62963},{"Name":"Fourfold First Cast/畫火圈 ","type":1,"radius":23.2,"color":1349909939,"thicc":5.0,"refActorNPCNameID":11404,"refActorRequireCast":true,"refActorCastId":[31054,31013,31014],"refActorComparisonType":6,"Filled":true}],"Phase":1}
```

***

**BOSS技能存了啥**
```
~Lv2~{"Name":"P8S 存了分散","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"","type":1,"radius":0.0,"overlayBGColor":3355443200,"overlayTextColor":4278255599,"overlayFScale":1.5,"thicc":0.0,"overlayText":"< 分散_等会放 >","refActorNPCNameID":11399,"refActorUseCastTime":true,"refActorCastTimeMax":60.0,"refActorUseOvercast":true,"refActorRequireBuff":true,"refActorBuffId":[2552],"refActorComparisonType":6,"onlyTargetable":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":60.0,"Match":"(11399>30996)"}],"Phase":1}
```
```
~Lv2~{"Name":"P8S 存了分摊","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"","type":1,"radius":0.0,"overlayBGColor":3355443200,"overlayTextColor":4294965504,"overlayFScale":1.5,"thicc":0.0,"overlayText":"> 分摊_等会放 <","refActorNPCNameID":11399,"refActorUseCastTime":true,"refActorCastTimeMax":60.0,"refActorUseOvercast":true,"refActorRequireBuff":true,"refActorBuffId":[2552],"refActorComparisonType":6,"onlyTargetable":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":60.0,"Match":"(11399>30997)"},{"Type":2,"Duration":60.0,"Match":"(11399>30998)"}],"Phase":1}
```
```
~Lv2~{"Name":"P8S 44分摊","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"","type":1,"radius":0.0,"overlayBGColor":3355443200,"overlayTextColor":4278190335,"overlayFScale":1.5,"thicc":0.0,"overlayText":">>> 4人分摊_等会放 <<<","refActorNPCNameID":11399,"refActorUseCastTime":true,"refActorCastTimeMax":60.0,"refActorUseOvercast":true,"refActorRequireBuff":true,"refActorBuffId":[2552],"refActorComparisonType":6,"onlyTargetable":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":60.0,"Match":"(11399>30999)"}],"Phase":1}
```

***

**存储分散重叠警告**
```
~Lv2~{"Name":"P8S 存储技分散警察","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"","type":1,"radius":6.2,"color":3355508223,"thicc":5.0,"refActorPlaceholder":["<2>","<3>","<4>","<5>","<6>","<7>","<8>"],"refActorComparisonType":5},{"Name":"","type":1,"radius":6.2,"color":1342177535,"thicc":5.0,"refActorPlaceholder":["<1>","<2>","<3>","<4>","<5>","<6>","<7>","<8>"],"refActorComparisonType":5,"refActorType":1,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":6.5,"Match":"(11399>31005)"}],"MaxDistance":6.2,"UseDistanceLimit":true,"DistanceLimitType":1,"Phase":1}
```

***

**2人分摊提醒(如果是固定分摊对象,填你组另外一个人的名字,可以连线到他,不填就只提醒不连线)**
```
~Lv2~{"Name":"P8S 分摊提醒","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"分摊搭档","type":1,"radius":0.0,"color":3372217088,"thicc":5.0,"refActorName":"名字填这","onlyTargetable":true,"tether":true},{"Name":"Reminder","type":1,"radius":0.0,"overlayBGColor":4278190080,"overlayTextColor":4294959104,"overlayVOffset":2.0,"overlayFScale":2.0,"thicc":0.0,"overlayText":"> 2人分摊 <","refActorType":1}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":6.5,"Match":"(11399>31006)"}],"MaxDistance":6.2,"UseDistanceLimit":true,"DistanceLimitType":1,"Phase":1}
```

***

**显示BOSS对你的直线AOE**
```
~Lv2~{"Name":"P8S BOSS八方分散直线AOE","Group":"P8S-1","ZoneLockH":[1088],"ElementsL":[{"Name":"","type":3,"refY":30.0,"radius":2.5,"color":1677766143,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31007],"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"FaceMe":true}],"Phase":1}
```

***

**显示哪两个火坑要放AOE**
```
~Lv2~{"Name":"P8S 场地大钢铁范围","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Cardinal","type":1,"offY":30.0,"radius":23.2,"color":1349909939,"refActorNPCNameID":11404,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true,"Filled":true,"LimitRotation":true,"RotationMax":3.1241393,"RotationMin":3.159046},{"Name":"Cardinal","type":1,"offY":30.0,"radius":23.2,"color":1349909939,"refActorNPCNameID":11404,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true,"Filled":true,"LimitRotation":true,"RotationMax":1.553343,"RotationMin":1.5882496},{"Name":"Cardinal","type":1,"offY":30.0,"radius":23.2,"color":1349909939,"refActorNPCNameID":11404,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true,"Filled":true,"LimitRotation":true,"RotationMax":-0.017453292,"RotationMin":0.017453292},{"Name":"Cardinal","type":1,"offY":30.0,"radius":23.2,"color":1349909939,"refActorNPCNameID":11404,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true,"Filled":true,"LimitRotation":true,"RotationMax":-1.5882496,"RotationMin":-1.553343},{"Name":"Intercardinal","type":1,"offY":42.38,"radius":23.2,"color":1349909939,"refActorNPCNameID":11404,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true,"Filled":true,"LimitRotation":true,"RotationMax":-0.80285144,"RotationMin":-0.7679449},{"Name":"Intercardinal","type":1,"offY":42.38,"radius":23.2,"color":1349909939,"refActorNPCNameID":11404,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true,"Filled":true,"LimitRotation":true,"RotationMax":2.3387413,"RotationMin":2.3736477},{"Name":"Intercardinal","type":1,"offY":42.38,"radius":23.2,"color":1349909939,"refActorNPCNameID":11404,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true,"Filled":true,"LimitRotation":true,"RotationMax":0.7679449,"RotationMin":0.80285144},{"Name":"Intercardinal","type":1,"offY":42.38,"radius":23.2,"color":1349909939,"refActorNPCNameID":11404,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true,"Filled":true,"LimitRotation":true,"RotationMax":-2.3736477,"RotationMin":-2.3387413}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.0,"Match":"(11399>30960)","MatchDelay":9.3},{"Type":2,"Duration":1.0,"Match":"(11399>30960)","MatchDelay":18.3}],"Phase":1,"Freezing":true,"FreezeFor":6.6,"IntervalBetweenFreezes":5.0}
```

***

**车轴踩地板分散重叠警告**
```
~Lv2~{"Name":"P8S 踩地板分散警察","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"","type":1,"radius":6.2,"color":3355508223,"thicc":5.0,"refActorPlaceholder":["<2>","<3>","<4>","<5>","<6>","<7>","<8>"],"refActorComparisonType":5},{"Name":"","type":1,"radius":6.2,"color":1342177535,"thicc":5.0,"refActorPlaceholder":["<1>","<2>","<3>","<4>","<5>","<6>","<7>","<8>"],"refActorComparisonType":5,"refActorType":1,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":12.5,"Match":"(11399>31027)"}],"MaxDistance":6.2,"UseDistanceLimit":true,"DistanceLimitType":1,"Phase":1}
```

***

**小蛇停在哪**
```
~Lv2~{"Name":"P8S 小蛇停在哪","Group":"P8S-1","ZoneLockH":[1088],"ElementsL":[{"Name":"","type":1,"radius":3.0,"color":3372155125,"thicc":5.0,"refActorNPCNameID":11517,"refActorRequireCast":true,"refActorCastId":[31019],"refActorComparisonType":6,"tether":true,"Filled":true}],"Phase":1}
```
```
~Lv2~{"Name":"P8S 小蛇位置强调","Group":"P8S-1","ZoneLockH":[1088],"ElementsL":[{"Name":"","type":3,"refX":-1.0,"refY":1.0,"offX":1.0,"offY":-1.0,"radius":0.0,"color":3372155106,"thicc":4.0,"refActorNPCNameID":11517,"refActorComparisonType":6,"onlyTargetable":true},{"Name":"","type":3,"refX":-1.0,"refY":-1.0,"offX":1.0,"offY":1.0,"radius":0.0,"color":3372155106,"thicc":4.0,"refActorNPCNameID":11517,"refActorComparisonType":6,"onlyTargetable":true}],"Phase":1}
```

***

**检查是否面向小蛇,确保红线区域内不存在紫线就不会被石化**
```
~Lv2~{"Name":"P8S 石化面向检查","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"","type":3,"refY":50.0,"radius":0.0,"thicc":10.0,"refActorType":1,"includeRotation":true,"AdditionalRotation":0.80285144},{"Name":"","type":3,"refY":50.0,"radius":0.0,"thicc":10.0,"refActorType":1,"includeRotation":true,"AdditionalRotation":5.480334}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":7.5,"Match":"(11517>31019)"}],"Phase":1}
```

***

**强化蛇外部场地AOE**
```
~Lv2~{"Name":"P8S 强化蛇外部场地AOE","Group":"P8S-1","ZoneLockH":[1088],"ElementsL":[{"Name":"","type":3,"refY":40.0,"radius":5.0,"color":1677762815,"refActorNPCNameID":11405,"refActorRequireCast":true,"refActorCastId":[31026],"refActorUseCastTime":true,"refActorCastTimeMax":8.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"onlyVisible":true}],"Phase":1}
```

***

**显示分摊和探照灯的人**
```
~Lv2~{"Name":"P8S 强化蛇特殊buff","Group":"P8S-1","ZoneLockH":[1088],"ElementsL":[{"Name":"Stack","type":1,"radius":5.0,"overlayBGColor":4278190080,"overlayTextColor":4278190335,"thicc":7.5,"overlayText":">>> 4人分摊 <<<","refActorName":"*","refActorRequireBuff":true,"refActorBuffId":[3327],"refActorUseBuffTime":true,"refActorBuffTimeMax":9.0,"onlyTargetable":true},{"Name":"Petrifaction","type":1,"radius":2.0,"color":4278255605,"overlayBGColor":4278190080,"overlayTextColor":3355508223,"thicc":10.0,"overlayText":"石化","refActorName":"*","refActorRequireBuff":true,"refActorBuffId":[3352],"refActorUseBuffTime":true,"refActorBuffTimeMax":9.0,"onlyTargetable":true}],"Phase":1}
```

***

**强化车大钢铁或击退**
```
~Lv2~{"Name":"P8S 强化车大钢铁或击退","Group":"P8S-1","ZoneLockH":[1088],"ElementsL":[{"Name":"Crush/Out","type":1,"offY":20.0,"radius":30.0,"color":1677780223,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31237],"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"Filled":true},{"Name":"Impact/Knockback","type":1,"offY":20.0,"radius":0.0,"color":4278190335,"overlayBGColor":4278190080,"overlayTextColor":4278190335,"overlayFScale":5.0,"thicc":10.0,"overlayText":"击退","refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31236],"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true,"onlyTargetable":true,"tether":true}],"Phase":1}
```

***

**车轴连续技提示 (需要版本v2.1.0.7以上才会生效)**
```
~Lv2~{"Name":"P8S 车轴连续技-1","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Knockback","type":4,"radius":20.0,"coneAngleMax":360,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31036],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"AOE","type":1,"radius":30.0,"color":1677721855,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31037],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"Dash","type":3,"refY":40.0,"radius":7.0,"color":1677721855,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31035],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.5,"Match":"(11399>31032)","MatchDelay":0.5}],"Freezing":true,"FreezeFor":11.3,"IntervalBetweenFreezes":20.0,"Phase":1}
```
```
~Lv2~{"Name":"P8S 车轴连续技-2","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Knockback","type":4,"radius":20.0,"coneAngleMax":360,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31036],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"AOE","type":1,"radius":30.0,"color":1677721855,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31037],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"Dash","type":3,"refY":40.0,"radius":7.0,"color":1677721855,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31035],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.5,"Match":"(11399>31032)","MatchDelay":3.3}],"Freezing":true,"FreezeFor":14.0,"IntervalBetweenFreezes":20.0,"FreezeDisplayDelay":8.9,"Phase":1}
```
```
~Lv2~{"Name":"P8S 车轴连续技-3","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Knockback","type":4,"radius":20.0,"coneAngleMax":360,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31036],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"AOE","type":1,"radius":30.0,"color":1677721855,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31037],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"Dash","type":3,"refY":40.0,"radius":7.0,"color":1677721855,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31035],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.5,"Match":"(11399>31032)","MatchDelay":5.5}],"Freezing":true,"FreezeFor":15.4,"IntervalBetweenFreezes":20.0,"FreezeDisplayDelay":11.9,"Phase":1}
```
```
~Lv2~{"Name":"P8S 车轴连续技-4","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Knockback","type":4,"radius":20.0,"coneAngleMax":360,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31036],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"AOE","type":1,"radius":30.0,"color":1677721855,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31037],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"Dash","type":3,"refY":40.0,"radius":7.0,"color":1677721855,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31035],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.5,"Match":"(11399>31032)","MatchDelay":7.5}],"Freezing":true,"FreezeFor":15.8,"IntervalBetweenFreezes":20.0,"FreezeDisplayDelay":13.3,"Phase":1}
```

***

**车轴连续技提前显示(比较淡)**
```
~Lv2~{"Name":"P8S 车轴连续技提前显示-2","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Knockback","type":4,"radius":20.0,"coneAngleMax":360,"color":1006690047,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31036],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"AOE","type":1,"radius":30.0,"color":503373567,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31037],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"Dash","type":3,"refY":40.0,"radius":7.0,"color":503373567,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31035],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.5,"Match":"(11399>31032)","MatchDelay":3.3}],"Freezing":true,"FreezeFor":8.9,"IntervalBetweenFreezes":20.0,"Phase":1}
```
```
~Lv2~{"Name":"P8S 车轴连续技提前显示-3","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Knockback","type":4,"radius":20.0,"coneAngleMax":360,"color":1006690047,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31036],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"AOE","type":1,"radius":30.0,"color":503373567,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31037],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"Dash","type":3,"refY":40.0,"radius":7.0,"color":503373567,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31035],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.5,"Match":"(11399>31032)","MatchDelay":5.5}],"Freezing":true,"FreezeFor":11.9,"IntervalBetweenFreezes":20.0,"FreezeDisplayDelay":6.8,"Phase":1}
```
```
~Lv2~{"Name":"P8S 车轴连续技提前显示-4","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Knockback","type":4,"radius":20.0,"coneAngleMax":360,"color":1006690047,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31036],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"AOE","type":1,"radius":30.0,"color":503373567,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31037],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true},{"Name":"Dash","type":3,"refY":40.0,"radius":7.0,"color":503373567,"thicc":4.0,"refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31035],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.5,"Match":"(11399>31032)","MatchDelay":7.5}],"Freezing":true,"FreezeFor":13.3,"IntervalBetweenFreezes":20.0,"FreezeDisplayDelay":9.8,"Phase":1}
```

***

**车轴连续技处理位置提醒**
```
~Lv2~{"Name":"P8S 车轴连续技处理位置提醒","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"Knockback","type":1,"radius":0.0,"overlayBGColor":4278190080,"overlayTextColor":4278190335,"overlayFScale":1.5,"thicc":0.0,"overlayText":"Last: >>> 击退 <<<","refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31036],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"FillStep":15.0,"refActorComparisonType":6,"includeRotation":true},{"Name":"AOE","type":1,"radius":0.0,"color":1677721855,"overlayBGColor":4278190080,"overlayTextColor":4278255615,"overlayFScale":1.5,"thicc":0.0,"overlayText":"Last: <<< AOE远离 >>>","refActorNPCNameID":11399,"refActorRequireCast":true,"refActorCastId":[31037],"refActorCastTimeMin":9.0,"refActorCastTimeMax":12.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true,"tether":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":1.5,"Match":"(11399>31032)","MatchDelay":7.5}],"Phase":1,"Freezing":true,"FreezeFor":15.8,"IntervalBetweenFreezes":20.0}
```

***

**场地黑线位置强化提醒**
```
~Lv2~{"Name":"P8S 场地黑线强化","Group":"P8S-1","ZoneLockH":[1088],"DCond":5,"ElementsL":[{"Name":"","type":2,"refX":93.0,"refY":80.0,"offX":93.0,"offY":120.0,"radius":0.0,"thicc":5.0},{"Name":"","type":2,"refX":107.0,"refY":80.0,"offX":107.0,"offY":120.0,"radius":0.0,"thicc":5.0},{"Name":"","type":2,"refX":80.0,"refY":107.0,"offX":120.0,"offY":107.0,"radius":0.0,"thicc":5.0},{"Name":"","type":2,"refX":80.0,"refY":93.0,"offX":120.0,"offY":93.0,"radius":0.0,"thicc":5.0}],"UseTriggers":true,"Triggers":[{"Type":2,"Duration":8.0,"Match":">30993"},{"Type":2,"Duration":8.0,"Match":">30992"},{"Type":2,"Duration":8.0,"Match":">31058"},{"Type":2,"Duration":8.0,"Match":">31059"}],"Phase":1}
```

***

## >>> P8S 本体 >>>

**左右半场AOE**
```
~Lv2~{"Name":"P8S2 左右半场AOE","Group":"P8S-2","ZoneLockH":[1088],"ElementsL":[{"Name":"Right","type":3,"refX":-10.0,"refY":45.0,"offX":-10.0,"radius":10.0,"color":1677721855,"refActorNPCNameID":11402,"refActorRequireCast":true,"refActorCastId":[31192],"refActorUseCastTime":true,"refActorCastTimeMax":7.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true},{"Name":"Left","type":3,"refX":10.0,"refY":45.0,"offX":10.0,"radius":10.0,"color":1677721855,"refActorNPCNameID":11402,"refActorRequireCast":true,"refActorCastId":[31191],"refActorUseCastTime":true,"refActorCastTimeMax":7.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true}],"Phase":2}
```

***

**横向直线AOE第几排安全**
```
~Lv2~{"Name":"P8S2 第几排安全","Group":"P8S-2","ZoneLockH":[1088],"ElementsL":[{"Name":"","type":3,"refY":40.0,"radius":5.0,"color":1677787131,"refActorNPCNameID":11406,"refActorRequireCast":true,"refActorCastId":[31371],"refActorCastTimeMax":7.0,"refActorUseOvercast":true,"refActorComparisonType":6,"includeRotation":true}],"Phase":2}
```

***

**显示最后阶段塔的分布**
```
~Lv2~{"Name":"P8S2 最后阶段塔刷哪","Group":"P8S-2","ZoneLockH":[1088],"ElementsL":[{"Name":"","type":1,"radius":3.0,"color":4278190335,"thicc":5.0,"refActorNPCNameID":11402,"refActorRequireCast":true,"refActorCastId":[31196],"refActorUseCastTime":true,"refActorCastTimeMin":3.0,"refActorCastTimeMax":7.0,"refActorComparisonType":6},{"Name":"","type":1,"radius":3.0,"color":4278255611,"thicc":5.0,"refActorNPCNameID":11402,"refActorRequireCast":true,"refActorCastId":[31196],"refActorUseCastTime":true,"refActorCastTimeMax":3.0,"refActorComparisonType":6}],"Phase":2}
```