Welcome to the VRCAvatars3Validator wiki!

# Details of Rule file

- 1 rule to 1 C# file
- implement `IRule` interface
  - property `RuleSummary` : Rule summary (show in tool window)
  - function `Validate` function : validate to avatar. 
    - args
      - VRCAvatarDescriptor : validated avatar
      - RuleItemOptions : settingable options in each rule
    - return
      - IEnumerable<ValidateResult> : results of validation
- [optional] implement `Settingable` interface
  - function `OnGUI` : GUI for rule settings (show in settings window)
  - It can be having settable validation to each rule
- put in `Rules` folder

## ValidateResult
- Target : fix target
- ResultType
  - have 2 types
    - Error : should fix before uploading avatar
    - Warning : may fix before uploading avatar. (This may be special setting for avatar's gimmick)
- Result Message : detail of result of validation
- [optional] Solution Message : how to fix
- [optional] AutoFix : function of auto fix

# How to add new rule

1. It duplicate template file and create rule script. You can select way of duplicate.
  - Select Create> C# VRCAvatars3ValidatorRule in Project window
  - Select Assets> Create> C# VRCAvatars3ValidatorRule at Unity top menu.
  - Duplicate TemplateRule.cs file in Rules folder by Left click> Duplicate
2. Put new rule script in Rules folder ( `Assets/VRCAvatars3Validator/Editor/Rules` ).
3. Reopen tool window.

Please PR to github repository if add new rule https://github.com/gatosyocora/VRCAvatars3Validator