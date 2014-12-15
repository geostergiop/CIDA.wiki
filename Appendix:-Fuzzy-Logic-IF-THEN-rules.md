Fuzzy sets along with linguistic IF-THEN rules are used to calculate the fuzzy value of the expected time-based impact value. Rules are usually expressed in the form: `IF variable IS property THEN action`. 

Initially a processing stage invokes the appropriate IF-THEN rules and generates a result for each rule. Then these results are combined to output a set of truth values. Each IF-THEN result is, essentially, a membership function and truth value controlling the output set, i.e. the linguistic variables impact and time. 

Membership sets are dynamically created for each Critical Infrastructure during CIDA's analysis. Yet, the IF-THEN rules used by CIDA to combine fuzzy sets and calculate output are the following:

***

`RULEBLOCK No1`  
        `// Use 'min' for 'and' (also implicit use 'max')`  
        `// for 'or' to fulfill DeMorgan's Law)`  
	`AND : MIN;`  
	`// Use 'min' activation method`  
	`ACT : MIN;`  
	`// Use 'max' accumulation method`  
	`ACCU : MAX;` 
  
	`RULE 1 : IF Impact IS Very_High AND Time IS Early THEN Impact_T is Medium;`
	`RULE 2 : IF Impact IS Very_High AND Time IS Medium THEN Impact_T is High;`
	`RULE 3 : IF Impact IS Very_High AND Time IS Late THEN Impact_T is Very_High;`
	`RULE 4 : IF Impact IS Very_High AND Time IS Very_Late THEN Impact_T is Very_High;`

	`RULE 5 : IF Impact IS High AND Time IS Early THEN Impact_T is Medium;`
	`RULE 6 : IF Impact IS High AND Time IS Medium THEN Impact_T is Medium;`
	`RULE 7 : IF Impact IS High AND Time IS Late THEN Impact_T is High;`
	`RULE 8 : IF Impact IS High AND Time IS Very_Late THEN Impact_T is High;`

	`RULE 9 : IF Impact IS Medium AND Time IS Early THEN Impact_T is Low;`
	`RULE 10 : IF Impact IS Medium AND Time IS Medium THEN Impact_T is Medium;`
	`RULE 11 : IF Impact IS Medium AND Time IS Late THEN Impact_T is Medium;`
	`RULE 12 : IF Impact IS Medium AND Time IS Very_Late THEN Impact_T is Medium;`

	`RULE 13 : IF Impact IS Low AND Time IS Early THEN Impact_T is Very_Low;`
	`RULE 14 : IF Impact IS Low AND Time IS Medium THEN Impact_T is Very_Low;`
	`RULE 15 : IF Impact IS Low AND Time IS Late THEN Impact_T is Low;`
	`RULE 16 : IF Impact IS Low AND Time IS Very_Late THEN Impact_T is Low;`

	`RULE 17 : IF Impact IS Very_Low AND Time IS Early THEN Impact_T is Very_Low;`
	`RULE 18 : IF Impact IS Very_Low AND Time IS Medium THEN Impact_T is Very_Low;`
	`RULE 19 : IF Impact IS Very_Low AND Time IS Late THEN Impact_T is Very_Low;`
	`RULE 20 : IF Impact IS Very_Low AND Time IS Very_Late THEN Impact_T is Very_Low;` 

`END_RULEBLOCK`

***
