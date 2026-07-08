Question: Pseudocode for a function that check if a string is a palindrome

FUNCTION ispalindrome(text)

   SET forward = 0
   SET backward = length of text - 1

WHILE forward < backward:

    IF text[forward] is not equal to text[backward]:
        RETURN FALSE
              
        INCREMENT forward by 1
        DECREMENT backward by 1

RETURN  TRUE
    END FUNCTION


Question: Implement your solution in python
Answer:
  def ispalindrome(text):
    text = text.lower()   # make everything lowercase

    forward = 0
    backward = len(text) - 1

    while forward < backward:
        if text[forward] != text[backward]:
            return False
        forward += 1
        backward -= 1

    return True



Question: My test cases

print(ispalindrome("racecar"))
print(ispalindrome("hello"))
print(ispalindrome("a man a plan a canal panama"))

## comments explaining my reasoning

First i understood the defination of a palindrome
i compared the first and last character moving inward.
i use while loop and i check the inequality for forward and backward.


## Step 2 - Use AI to learn

1. what is the time complexity?
ANSWER:
The algorith runs in 0(n) time,that means the more the length of the time.
(n) is the length of the string or input.

2. What edge cases might I miss?
ANSWER:
it could'nt ignore space,punctuation,cases and non-alphanumeric characters.

3. Are there better approaches?
ANSWER:
Introducing two-pointer solution is one of the best approaches in terms of performance and clarity. Any improvements would mainly depend on input requirements rather than algorithmic efficiency.


# step 3  reflection
Question: 
  What did you learn from solving it before asking AI?

Answer:

  What i learnt from solving it,before using ai
  i understood how palindrome works and how to impliment it in python,
  i will write a code,run it to see the error and debug.

Question: 
  How is your understanding different now?

 Answer: 
  Honestly i am trying my best to learn and understand,and i can say that i am improving everyday.

Question:
  Could you now write similar functions (e.g., reverse a string) without help?

 Answer: 
  Not really, i am still a begininer but with the help of ai i can. 





    

           