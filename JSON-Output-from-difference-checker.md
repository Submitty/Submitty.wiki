How the differences between instructor and student files will be output in JSON:    
<pre>
"differences"=[    
	{    
		"instructor":    
		{
			"line": "single line number"    
			"line_mult": ["line number", "line number..."]     
			// only line or line_mult    
			"word_num":["word number", "word number..."]    
			"char_range":[["start","stop"]["start","stop"]]    
			"char_num":["char number", "char number..."]    
			//only one of previous 3 allowed    
			//if word_num, char_range and char_num are not present or -1, then highlight whole line    
		}    
		"student"    
		{    
		"line": "single line number"    
			"line_mult": ["line number", "line number..."]     
			// only line or line_mult    
			"word_num":["word number", "word number..."]    
			"char_range":[["start","stop"]["start","stop"]]    
			"char_num":["char number", "char number..."]    
			//only one of previous 3 allowed    
			//if word_num, char_range and char_num are not present or -1, then highlight whole line    
		},{    
		"instructor":    
			{"stuff"}    
		"student"    
			{"stuff"}    
		}    
	]  
</pre>  
