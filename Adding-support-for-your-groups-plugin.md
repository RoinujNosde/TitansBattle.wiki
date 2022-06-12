Adding support for TitansBattle is as simple as extending two classes and registering one of them.

**Steps:**
1. Extending [Group](https://github.com/RoinujNosde/TitansBattle/blob/master/src/main/java/me/roinujnosde/titansbattle/types/Group.java). (Example [here](https://github.com/RoinujNosde/TitansBattle/blob/master/src/main/java/me/roinujnosde/titansbattle/types/SimpleClansGroup.java))
2. Extending [GroupManager](https://github.com/RoinujNosde/TitansBattle/blob/master/src/main/java/me/roinujnosde/titansbattle/managers/GroupManager.java). (Example [here](https://github.com/RoinujNosde/TitansBattle/blob/master/src/main/java/me/roinujnosde/titansbattle/managers/SimpleClansGroupManager.java))
3. Fetch TitansBattle's instance and register your GroupManager:
```java
@Override
public void onEnable() {
    TitansBattle tb = TitansBattle.getInstance();
    GroupManager gm = new YourGroupManager(tb);
    tb.setGroupManager(gm);
}
```
