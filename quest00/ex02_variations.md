# modify palindrome Ignore spaces and punctuation, Be case-insensitive.

def ispalindrome(text):
    text = text.lower() # make lower case
    text = "".join(char for char in text if char.isalnum())

    forward = 0
    backward = len(text) - 1

    while forward < backward:
        if text[forward] != text[backward]:
            return False
        forward += 1
        backward -= 1

    return True



 ## After your first attempt, ask AI:
I modified my palindrome function to handle more cases.
Did I miss anything? Can it be more efficient?


ANSWER:
palindrome function is well written and handles most practical cases correctly. By converting the text to lowercase and removing all non-alphanumeric characters before checking, you’ve made it much more robust than the basic version. It now works for sentences with spaces, punctuation, and mixed capitalization, which is exactly what interviewers often expect. 



Question:
    Reflect on what AI added that you didn't consider initially.

Answer:
    I initially focused on correctness of the core palindrome logic — comparing characters from both ends moving inward. That shows strong algorithmic understanding.
    