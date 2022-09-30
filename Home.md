```
Author: giaminhhoang
Branch: fortune_teller
Commit: e8f7598e372f086bfc0b7f924afc3ec0edea2d29
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build succeeded | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |
|  |  | Fortune telling checks out for me in autumn | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -4,6 +4,6 @@

 (pick from 'spring', 'summer', 'autumn', 'winter')
 Please enter an adjective:
 Please enter another adjective:
+
 Here is your description:
-
 You, the clever STL guru that eats UB for breakfast

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
Here is your description:

You, the clever STL guru that eats UB for breakfast

```


--------

</details>


<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for me in autumn</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -4,6 +4,6 @@

 (pick from 'spring', 'summer', 'autumn', 'winter')
 Please enter an adjective:
 Please enter another adjective:
+
 Here is your description:
-
 I, the clever coding beast that finds errors quicker than the compiler

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
Here is your description:

I, the clever coding beast that finds errors quicker than the compiler

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
