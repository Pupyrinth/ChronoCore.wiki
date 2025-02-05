The defaults for this file is:
```toml
[Generator]
  #If the generator should explode when it's full on Power and still On.
  #Default = true
  Unstable = true
  #
  #How much power the generator should generate.
  #Range = 1-5000
  #Default = 500
  Generate_Amount = 500
  #
  #If Unstable is Enabled, should the Generator damage the environment.
  #Default = true
  Does_Damage = true

[Energy_Cost]
  #How much energy it should cost to craft the Auto Power Module.
  #Range = 1-100000
  #Default = 5000
  Auto_Power_Module = 5000
  #
  #How much energy it should cost to craft the Charged Acutoreite.
  #Range = 1-100000
  #Default = 6000
  Charged_Acutoreite = 6000

  [Energy_Cost.Voidbridge]
    #How much energy it should cost to charge the Voidbridge.
    #Range = 1-100000
    #Default = 5000
    Energy_Cost = 5000
    #
    #How much energy it should cost to travel to another dimension.
    #Range = 1-100000
    #Default = 250
    Usage_Cost = 250
```

# History
- [2.0.0](https://github.com/Aethrexal/Eternally-Random/wiki/Changelogs#2.0.0): Common config was created.