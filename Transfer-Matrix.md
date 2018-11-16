### Transfer Matrix

FDMS

`Convert all transfer matrix variables to 1.0.0.0 (except National Account (volume)) and splice in country desk forecast							
Group: Variable in Transfer Matrix Variables							
	{VariableParameter1} = addtail({Variable}, ".1.0.0.0")						
	{Country}|{VariableParameter1}.Scale[t] = {Country}|{Variable}.Scale[t]						
	If Variable not in group 'National Account variables (Volume)'						
		Then					
			If Variable in group 'Transfer Matrix variables, to be buttspliced only'				
				Then			
					{Country}|{VariableParameter1}[t] = buttsplice(AMECO Historical!{Country}|{VariableParameter1}[t], {Country}|{Variable}[t], MsSpliceDirection.Forward)		
				Else			
					If Variable in group 'Transfer Matrix variables, to be merged'		
						Then	
							{Country}|{VariableParameter1}[t] = merge({Country}|{Variable}[t], AMECO Historical!{Country}|{VariableParameter1}[t])
						Else	
							{Country}|{VariableParameter1}[t] = buttsplice(ratiosplice(AMECO Historical!{Country}|{VariableParameter1}[t], {Country}|{Variable}[t], MsSpliceDirection.Forward), {Country}|{Variable}[t], MsSpliceDirection.Forward)
			{Country}|{VariableParameter1}.Source[t] = iin(AMECO Historical!{Country}|{VariableParameter1}[t], iin({Country}|{Variable}[t], "", "Country desk forecast")), (Now-5)-(Now+5)				
		Else					
`