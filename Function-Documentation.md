# Function Documentation
## Table of Contents
* [*](#)
* [+](#-1)
* [-](#-)
* [/](#-2)
* [abs](#abs)
* [capitalize](#capitalize)
* [ceil](#ceil)
* [coalesce](#coalesce)
* [contains](#contains)
* [decode_base32](#decode_base32)
* [duration](#duration)
* [float](#float)
* [floor](#floor)
* [greatest](#greatest)
* [hasprefix](#hasprefix)
* [hassuffix](#hassuffix)
* [index](#index)
* [int](#int)
* [least](#least)
* [length](#length)
* [ln](#ln)
* [log2](#log2)
* [lowercase](#lowercase)
* [negate](#negate)
* [now](#now)
* [nth](#nth)
* [nullif](#nullif)
* [parse_time](#parse_time)
* [power](#power)
* [randfloat](#randfloat)
* [randint](#randint)
* [regexp_find](#regexp_find)
* [regexp_matches](#regexp_matches)
* [replace](#replace)
* [reverse](#reverse)
* [sqrt](#sqrt)
* [strjoin](#strjoin)
* [sub](#sub)
* [uppercase](#uppercase)

---

## *
### Calling


* *(left, right)

### Arguments


* exactly 2 arguments must be provided
* must satisfy one of 

	* all arguments must be of type Int  
	* all arguments must be of type Float  
	* 
		* the 1st argument must be of type Duration  
		* the 2nd argument must be of type Int  

	* 
		* the 1st argument must be of type Duration  
		* the 2nd argument must be of type Float  

 

### Description
Returns the dot product of the two arguments.

---

## +
### Calling


* +(left, right)

### Arguments
must satisfy one of 

* 
	* at least 1 argument may be provided
	* at most 2 arguments may be provided
	* must satisfy one of 

		* all arguments must be of type Int  
		* all arguments must be of type Float  
		* all arguments must be of type Duration  
 

* 
	* exactly 2 arguments must be provided
	* the 1st argument must be of type Time  
	* the 2nd argument must be of type Duration  

 
### Description
Returns the sum of the two arguments.

---

## -
### Calling


* -(left, right)

### Arguments
must satisfy one of 

* 
	* at least 1 argument may be provided
	* at most 2 arguments may be provided
	* must satisfy one of 

		* all arguments must be of type Int  
		* all arguments must be of type Float  
		* all arguments must be of type Duration  
 

* 
	* exactly 2 arguments must be provided
	* the 1st argument must be of type Time  
	* the 2nd argument must be of type Duration  

 
### Description
Returns the difference between the two arguments.

---

## /
### Calling


* /(left, right)

### Arguments


* exactly 2 arguments must be provided
* must satisfy one of 

	* all arguments must be of type Int  
	* all arguments must be of type Float  
	* 
		* the 1st argument must be of type Duration  
		* the 2nd argument must be of type Int  

	* 
		* the 1st argument must be of type Duration  
		* the 2nd argument must be of type Float  

	* 
		* the 1st argument must be of type Duration  
		* the 2nd argument must be of type Duration  

 

### Description
Returns the division of the two arguments.

---

## abs
### Calling


* abs(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Int 
	* must be of type Float 
  

### Description
Returns the absolute value of x.

---

## capitalize
### Calling


* capitalize(text)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must be of type String  

### Description
Returns the text with all words capitalized.

---

## ceil
### Calling


* ceil(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Int 
	* must be of type Float 
  

### Description
Returns the ceiling of x.

---

## coalesce
### Calling


* coalesce(...args)

### Arguments


* at least 1 argument may be provided

### Description


* Returns the first non-null argument, or null if there isn't any.


---

## contains
### Calling


* contains(substring, text)
* contains(element, tuple)

### Arguments


* exactly 2 arguments must be provided
* must satisfy one of 

	* all arguments must be of type String  
	* the 2nd argument must be of type Tuple  
 

### Description


* Provided a String, returns whether it contains the given substring.
* Provided a Tuple, returns whether it contains the given element. 


---

## decode_base32
### Calling


* decode_base32(text)

### Arguments


* exactly 1 argument must be provided
* all arguments must be of type String  

### Description


* Decodes the text from Base32. Especially useful when using a datasource which stores text as byte fields.


---

## duration
### Calling


* duration(duration)
* duration(count, unit)

### Arguments
must satisfy one of 

* 
	* exactly 1 argument must be provided
	* the 1st argument must be of type String  

* 
	* exactly 2 arguments must be provided
	* the 1st argument must be of type Int  
	* the 2nd argument 

		* must be of type String 
		* must be one of: [string:"nanosecond" , string:"microsecond" , string:"millisecond" , string:"second" , string:"minute" , string:"hour" , string:"day" , string:"month" ] 
 

 
### Description


* Provided one argument, parses the duration as in https://golang.org/pkg/time/#ParseDuration
* Provided two arguments, returns the duration equal to count of unit.


---

## float
### Calling


* float(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Bool 
	* must be of type Int 
	* must be of type Float 
	* must be of type String 
  

### Description
Converts x to a Float.

---

## floor
### Calling


* floor(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Int 
	* must be of type Float 
  

### Description
Returns the floor of x.

---

## greatest
### Calling


* greatest(...xs)

### Arguments


* at least 1 argument may be provided
* must satisfy one of 

	* all arguments must be of type Int  
	* all arguments must be of type Float  
 

### Description
Returns the greatest argument.

---

## hasprefix
### Calling


* hasprefix(prefix, text)

### Arguments


* exactly 2 arguments must be provided
* all arguments must be of type String  

### Description
Returns whether the text begins with prefix.

---

## hassuffix
### Calling


* hassuffix(suffix, text)

### Arguments


* exactly 2 arguments must be provided
* all arguments must be of type String  

### Description
Returns whether the text ends with suffix.

---

## index
### Calling


* index(substring, text)
* index(element, tuple)

### Arguments


* exactly 2 arguments must be provided
* must satisfy one of 

	* all arguments must be of type String  
	* the 2nd argument must be of type Tuple  
 

### Description


* Provided a String, returns the index of the substring in the text, or -1 if the text doesn't contain it.
* Provided a Tuple, returns the index of the element in the tuple, or -1 if the tuple doesn't contain it.


---

## int
### Calling


* int(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Bool 
	* must be of type Int 
	* must be of type Float 
	* must be of type String 
  

### Description
Converts x to an Integer.

---

## least
### Calling


* least(...xs)

### Arguments


* at least 1 argument may be provided
* must satisfy one of 

	* all arguments must be of type Int  
	* all arguments must be of type Float  
 

### Description
Returns the least argument.

---

## length
### Calling


* length(seq)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type String 
	* must be of type Tuple 
  

### Description
Returns the length of the given Tuple or String.

---

## ln
### Calling


* ln(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Int 
	* must be of type Float 
  

### Description
Returns the natural logarithm of x.

---

## log2
### Calling


* log2(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Int 
	* must be of type Float 
  

### Description
Returns the logarithm base 2 of x.

---

## lowercase
### Calling


* lowercase(text)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must be of type String  

### Description
Returns the text in lowercase.

---

## negate
### Calling


* negate(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Int 
	* must be of type Float 
  

### Description
Returns x multiplied by -1.

---

## now
### Calling


* now()

### Arguments
exactly 0 arguments must be provided
### Description
Returns the current time.

---

## nth
### Calling


* nth(n, tuple)

### Arguments


* exactly 2 arguments must be provided
* the 1st argument must be of type Int  
* the 2nd argument must be of type Tuple  

### Description
Returns the element with index n in the tuple.

---

## nullif
### Calling


* nullif(to_replace, target)

### Arguments


* exactly 2 arguments must be provided

### Description


* Returns null if target equals to_replace, returns target otherwise.


---

## parse_time
### Calling


* parse_time(format, text)

### Arguments


* exactly 2 arguments must be provided
* all arguments must be of type String  

### Description


* Parses the text using the time format given. The format argument should encode the date 'Mon Jan 2 15:04:05 -0700 MST 2006'.


---

## power
### Calling


* power(x, exponent)

### Arguments


* exactly 2 arguments must be provided
* all arguments must be of type Float  

### Description
Returns x to the power of the exponent.

---

## randfloat
### Calling


* randfloat()
* randfloat(max)
* randfloat(min, max)

### Arguments


* at most 2 arguments may be provided
* all arguments must be of type Int  

### Description


* Provided no arguments, returns a pseudo-random Float in [0.0,1.0).
* Provided one argument, returns a pseudo-random Float in [0.0,max).
* Provided two arguments, returns a pseudo-random Float in [min,max).


---

## randint
### Calling


* randint()
* randint(max)
* randint(min, max)

### Arguments


* at most 2 arguments may be provided
* all arguments must be of type Int  

### Description


* Provided no arguments, returns a non-negative pseudo-random Int.
* Provided one argument, returns a non-negative pseudo-random Int in [0,max).
* Provided two arguments, returns a pseudo-random Int in [min,max).


---

## regexp_find
### Calling


* regexp_find(regexp, text)

### Arguments


* exactly 2 arguments must be provided
* all arguments must be of type String  

### Description
Returns the first match of regexp in the text.

---

## regexp_matches
### Calling


* regexp_matches(regexp, text)

### Arguments


* exactly 2 arguments must be provided
* all arguments must be of type String  

### Description
Returns a boolean indicating if the text matches the given regular expression.

---

## replace
### Calling


* replace(old, new, text)

### Arguments


* exactly 3 arguments must be provided
* all arguments must be of type String  

### Description
Returns the text with all the instances of old replaced with new.

---

## reverse
### Calling


* reverse(list)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type String 
	* must be of type Tuple 
  

### Description


* Provided a String, returns the reversed string.
* Provided a Tuple, returns the elements in reverse order.


---

## sqrt
### Calling


* sqrt(x)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must satisfy one of the following 

	* must be of type Int 
	* must be of type Float 
  

### Description
Returns the square root of x.

---

## strjoin
### Calling


* strjoin(delimiter, tuple)

### Arguments


* exactly 2 arguments must be provided
* the 1st argument must be of type String  
* the 2nd argument must be of type Tuple  

### Description
Returns the elements of the string tuple joined into a string separated by the delimiter.

---

## sub
### Calling


* sub(word, begin)
* sub(word, begin, end)

### Arguments


* at least 2 arguments may be provided
* at most 3 arguments may be provided
* the 1st argument must be of type String  
* the 2nd argument must be of type Int  
* if the 3rd argument is provided, then the 3rd argument must be of type Int   

### Description


* Provided two arguments, returns word[begin:].
* Provided three arguments, returns word[begin:end].


---

## uppercase
### Calling


* uppercase(text)

### Arguments


* exactly 1 argument must be provided
* the 1st argument must be of type String  

### Description
Returns the text in uppercase.
