![](https://github.com/mestato/PracticingPythonRosalind/blob/master/Fibonacci.jpeg)



Code for a regular fibonacci sequence. Provide the element number on the command line, it prints the fibonacci number:
```
import sys

number = int(sys.argv[1])

list = [1, 1]

if number == 1 or number == 2:
	print(1)
else:
	for i in range(2, number):
		next = list[int(i)-1] + list[int(i)-2]
		list.append(next)

print(list)
print(list[-1])

```