## Policy Reporter sends Notifications for already existing Violations

Kyverno recreate each PolicyReport once an hour. This mechanism has currently an issue which creates sometimes incomplete Reports. This leads to duplicated Notifications. I reported this [issue](https://github.com/kyverno/kyverno/issues/1921) to Kyverno, so it will be fixed hopefully in the near feature.