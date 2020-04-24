---
external help file: Pinja.Azure.Alerts-help.xml
Module Name: Pinja.Azure.Alerts
online version:
schema: 2.0.0
---

# New-AlertRuleOverwrite

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

```
New-AlertRuleOverwrite [-ResourceType] <String> [-Name] <String> [-ResourceFilter] <ScriptBlock>
 [[-FixSteps] <String[]>] [[-FixStepsLocation] <String>] [[-ValidationSteps] <String[]>]
 [[-ValidationStepsLocation] <String>] [[-Severity] <String>] [[-Criteria] <ScriptBlock>]
 [[-WindowSize] <TimeSpan>] [[-Frequency] <TimeSpan>] [[-InputObject] <PSObject[]>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -Criteria
{{ Fill Criteria Description }}

```yaml
Type: ScriptBlock
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -FixSteps
{{ Fill FixSteps Description }}

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -FixStepsLocation
{{ Fill FixStepsLocation Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:
Accepted values: Before, After, Replace

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Frequency
{{ Fill Frequency Description }}

```yaml
Type: TimeSpan
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
{{ Fill InputObject Description }}

```yaml
Type: PSObject[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Name
{{ Fill Name Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ResourceFilter
{{ Fill ResourceFilter Description }}

```yaml
Type: ScriptBlock
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ResourceType
{{ Fill ResourceType Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Severity
{{ Fill Severity Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:
Accepted values: Critical, Error, Warning, Information

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ValidationSteps
{{ Fill ValidationSteps Description }}

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ValidationStepsLocation
{{ Fill ValidationStepsLocation Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:
Accepted values: Before, After, Replace

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WindowSize
{{ Fill WindowSize Description }}

```yaml
Type: TimeSpan
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.Management.Automation.PSObject[]
## OUTPUTS

### System.Management.Automation.PSObject[]
## NOTES

## RELATED LINKS
