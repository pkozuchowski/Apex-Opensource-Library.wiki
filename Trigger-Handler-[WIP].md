# Table of Contents  
1. [Description](#description)  
1. [Overview](#overview)
    - [Trigger Handler](#trigger-handler)
    - [Trigger Dispatcher](#trigger-dispatcher)
    - [Trigger Context](#trigger-context)
    - [Trigger Settings](#trigger-settings)
    - [Interfaces](#interfaces)
    - [Custom Metadata](#custom-metadata)
    - [Custom Settings](#custom-settings)
1. [Basic Usage](#basic-usage)
1. [Multi-Tenant Environments](#multi-tenant-environments)


# Description
Trigger Handler is apex design pattern which solves a few problems which arouse around apex triggers:
1. If there's more than one trigger per SObject in org, order of trigger execution is not deterministic. Recommended practice is to have one trigger per SObject and delegate logic execution inside of it.
1. If above is implemented without Trigger Handler framework, each trigger file would have repeated code for checking trigger operation, ex:
```apex
    switch on Trigger.operationType {
        when BEFORE_INSERT {
            new AccountContactLinker().linkContactsToAccount(Trigger.new);
            /*...*/
        }
        when BEFORE_UPDATE {
            /*...*/
        }
        when BEFORE_DELETE {
            /*...*/
        }
        when AFTER_INSERT {
            /*...*/
        }
        when AFTER_UPDATE {
            /*...*/
        }
        when AFTER_DELETE {
            /*...*/
        }
        when AFTER_UNDELETE {
            /*...*/
        }
    }
```
Trigger Handler frameworks encapsulates this implementation and provide easy to extend virtual class with `onBeforeInsert(List<SObject> newRecords)` methods.


# Overview
##### Trigger Handler
This virtual class is the heart of framework. It contains virtual methods which should be overwritten, each one corresponding to trigger event:
```apex
    public virtual void onBeforeInsert(List<SObject> triggerNew, TriggerContext tc) {}
    public virtual void onAfterInsert(List<SObject> triggerNew, TriggerContext tc) {}

    public virtual void onBeforeUpdate(List<SObject> triggerNew, TriggerContext tc) {}
    public virtual void onAfterUpdate(List<SObject> triggerNew, TriggerContext tc) {}

    public virtual void onBeforeDelete(List<SObject> triggerOld, TriggerContext tc) {}
    public virtual void onAfterDelete(List<SObject> triggerOld, TriggerContext tc) {}

    public virtual void onAfterUndelete(List<SObject> triggerNew, TriggerContext tc) {}
```

Concrete trigger handler (ex. `AccountTriggerHandler`) should extend this class and override methods it needs to handle.


##### Trigger Dispatcher
Entry point of every trigger. This class encapsulates trigger context variables into TriggerContext instance and dispatches execution to correct Trigger Handler method. It may use Trigger Handler instance provided by developer or pull logic to run from custom metadata.

It contains 2 methods:
* `public static void runMetadataDefinedTriggers()` which runs triggers defined in custom metadata.
* `public static void run(TriggerHandler triggerHandler)` which runs concrete TriggerHandler class.

and 2 methods that are visible only in unit tests and provide ability to mock TriggerContext:
* `private static void runMetadataDefinedTriggers(TriggerContext triggerContext)`
* `private static void run(TriggerHandler triggerHandler, TriggerContext triggerContext)`


##### Trigger Context
This class serves following purposes:
1. It encapsulates Trigger variables into an immutable object that can be passed down to other classes. 
1. It's used as marker interface which indicates that this particual method is run in Trigger context - similarly to `SchedulableContext, QueueableContext and BatchableContext`, 
1. It contains methods that make record filtering easier and more verbose:
```apex
public SObject[] getRecords()
public Map<Id, SObject> getRecordsMap()
public Set<Id> getRecordsIds()
public SObject getOld(SObject record)
public Map<Id, SObject> getOldMap()
public Boolean isNew()
public Boolean isChanged()
public Boolean isChanged(SObject record, SObjectField field)
public Boolean isChangedTo(SObject record, SObjectField field, Object toValue)
public Boolean isChangedFrom(SObject record, SObjectField field, Object fromValue)
public Boolean isChangedFromTo(SObject record, SObjectField field, Object fromValue, Object toValue)
```


##### Trigger Settings
Settings class for manipulating trigger execution and mocking in tests.

Toggling trigger execution for SObject type:
```apex
TriggerSettings.disableTrigger(Account.SObject);
TriggerSettings.enableTrigger(Account.SObject);
```

Toggling all logic on custom setting level for current user:
```apex
TriggerSettings.disableAllLogic();
TriggerSettings.enableAllLogic();
```

Mocking custom metadata defined triggers:
```apex
TriggerSettings.mockMetadata(new List<TriggerLogic__mdt>{
    new TriggerLogic__mdt(Enabled__c = true, BeforeInsert__c = true, ApexClass__c='AccountContactLinker.cls')
});

TriggerSettings.mockSelector(new CustomTriggerLogicSelector());
```

##### Interfaces
* TriggerHandler.Logic\
test
* TriggerHandler.AsyncLogic

##### Custom Metadata

# Basic Usage
If you are not working in Multi-Tenant environment, the easiest way to start is by implementing TriggerHandler


# Multi-Tenant Environments
##### Defining logic in custom metadata
##### Parameterizing logic

# Components
| Type           | Name                  | Description  |
| ------         | ------                | ------------ |
| Apex Class     | TriggerContext        | Encapsulation of Trigger variables for current run, Marker interface         |
| Apex Class     | TriggerDispatcher     | Entry point to the trigger execution. Dispatches trigger execution to concrete TriggerHandler instance or custom metadata defined triggers          |
| Apex Class     | TriggerDispatcherTest | Unit Tests and examples for all trigger handler scenarios         |
| Apex Class     | TriggerHandler        | Virtual class         |
| Apex Class     | TriggerLogicSelector  | Selector class for querying and instantiating concrete classes of TriggerHandler.Logic defined in custom metadata         |
| Apex Class     | TriggerSettings       | This class can be used to disable/enable trigger for specific SOBject type or mock metadata defined logic         |
| Custom Setting | LogicSwitch__c        | Hierarchy custom setting which controls whether triggers / validation rules / flows should be ran for current user         |
| Custom Object  | TriggerLogic__mdt     | Custom metadata used to define trigger logic to be run without concrete TriggerHandler. In Multi-Tenant environments, this approach decouples Trigger Handler dependency between teams/packages          |
