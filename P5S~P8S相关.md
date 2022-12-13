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
~Lv2~{"Name":"P6S 钢铁月环","Group":"","ZoneLockH":[1084],"ElementsL":[{"Name":"钢铁1","type":1,"radius":15.0,"overlayText":"钢铁","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_AE_0a1.avfx","refActorVFXMax":10000},{"Name":"钢铁2","type":1,"radius":15.0,"overlayText":"钢铁","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_donutA_0a1.avfx","refActorVFXMax":10000},{"Name":"钢铁3","type":1,"radius":15.0,"overlayText":"钢铁","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_shartA_0a1.avfx","refActorVFXMax":10000},{"Name":"月环1","type":1,"radius":6.0,"Donut":8.5,"overlayText":"月环","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_shar_0a1.avfx","refActorVFXMax":10000},{"Name":"月环2","type":1,"radius":6.0,"Donut":8.5,"overlayText":"月环","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_AEtd_0a1.avfx","refActorVFXMax":10000},{"Name":"月环3","type":1,"radius":6.0,"Donut":8.5,"overlayText":"月环","refActorComparisonType":7,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_donu_0a1.avfx","refActorVFXMax":10000},{"Name":"分摊1","type":1,"radius":6.0,"color":2465566191,"overlayText":"分摊","refActorComparisonType":7,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_shar_0a1.avfx","refActorVFXMax":10000},{"Name":"分摊2","type":1,"radius":6.0,"color":2465566191,"overlayText":"分摊","refActorComparisonType":7,"includeHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0796_trg_AEts_0a1.avfx","refActorVFXMax":10000}]}
```

***

**麻将1-8**
```
~Lv2~{"Name":"P6S 麻将1-8","Group":"","ZoneLockH":[1084],"DCond":5,"ElementsL":[{"Name":"1","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"1","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a1t.avfx","refActorVFXMax":26000},{"Name":"2","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"2","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a2t.avfx","refActorVFXMax":26000},{"Name":"3","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"3","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a3t.avfx","refActorVFXMax":26000},{"Name":"4","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"4","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a4t.avfx","refActorVFXMax":26000},{"Name":"5","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"5","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a5t.avfx","refActorVFXMax":26000},{"Name":"6","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"6","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a6t.avfx","refActorVFXMax":26000},{"Name":"7","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"7","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a7t.avfx","refActorVFXMax":26000},{"Name":"8","type":1,"radius":0.0,"color":3372220415,"overlayBGColor":1895628028,"overlayTextColor":3355443452,"overlayFScale":1.72,"thicc":0.1,"overlayText":"8","refActorComparisonType":7,"includeOwnHitbox":true,"Filled":true,"refActorVFXPath":"vfx/lockon/eff/m0361trg_a8t.avfx","refActorVFXMax":26000}],"UseTriggers":true,"Triggers":[{"Type":2,"Match":"（11381>30820）"}]}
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
~Lv2~{"Name":"P7S 塔呢","Group":"","ZoneLockH":[1086],"ElementsL":[{"Name":"Tower","type":1,"radius":5.0,"color":1342177535,"overlayText":"塔","refActorNPCID":2013075,"refActorRequireAllBuffs":true,"refActorRequireBuffsInvert":true,"refActorComparisonType":4,"tether":true,"Filled":true,"LimitDistanceInvert":true,"DistanceSourceX":105.63135,"DistanceSourceY":85.99965,"DistanceSourceZ":-1.9073486E-06}]}
```

***

**一运安全点**
```
~Lv2~{"Name":"P7S 一运安全点","Group":"","ZoneLockH":[1086],"DCond":5,"ElementsL":[{"Name":"Station1","type":1,"offX":11.3,"offY":4.22,"offZ":-1.0,"radius":1.0,"thicc":2.5,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station2","type":1,"offX":19.6,"offY":17.66,"offZ":-1.0,"radius":1.0,"thicc":2.5,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station3","type":1,"offX":7.92,"offY":36.56,"offZ":-1.0,"radius":1.0,"thicc":2.5,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station4","type":1,"offX":-8.38,"offY":34.14,"offZ":-1.0,"radius":1.0,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station5","type":1,"offX":-19.1,"offY":17.74,"offZ":-1.0,"radius":1.0,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true},{"Name":"Station6","type":1,"offX":-12.18,"offY":3.82,"offZ":-1.0,"radius":1.0,"refActorNPCID":11374,"refActorComparisonType":4,"includeRotation":true,"onlyVisible":true,"Filled":true}],"UseTriggers":true,"Triggers":[{"Type":2,"TimeBegin":0.5,"Duration":25.0,"Match":"(11374>31311)"}]}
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