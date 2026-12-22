# Module 07: Strings - Practice Set

Attempt each problem before checking documentation. Write a method, test normal inputs, and test edge cases.

## Level 1: Fundamentals

1. **Length without `length()`**  
   Count characters using a loop. State how your solution treats Unicode surrogate pairs.

2. **Reverse a String**  
   Input: `developer`  
   Output: `repoleved`

3. **Count vowels and consonants**  
   Input: `Java Programming`  
   Ignore spaces and non-letters. Report vowel and consonant counts.

4. **Count digits, letters, whitespace, and special characters**  
   Input: `Java21 @Home`

5. **Toggle case**  
   Convert uppercase letters to lowercase and lowercase letters to uppercase. Leave other characters unchanged.

6. **Remove spaces**  
   Remove all whitespace from a String. Compare `replace()` with a character-loop approach.

## Level 2: Problem solving

7. **Palindrome**  
   Check whether a String reads the same forward and backward. First implement exact comparison, then implement a version that ignores case and non-alphanumeric characters.

8. **Anagram**  
   Check whether two strings contain the same letters with the same frequencies. Decide whether spaces and case matter.

9. **Character frequency**  
   Print each character and its count in first-seen order.

10. **First non-repeating character**  
    Return the first character whose frequency is one. Return an optional result or a clear sentinel if none exists.

11. **First repeating character**  
    Return the first character encountered for the second time.

12. **Remove duplicate characters**  
    Preserve the first occurrence of each character.

13. **Find the largest word**  
    Input: `Java makes backend development powerful`  
    Output: `development` (if tied, document your tie rule).

14. **Count words**  
    Handle leading, trailing, and repeated whitespace.

15. **Reverse words**  
    Input: `Java is powerful`  
    Output: `powerful is Java`

## Level 3: Interview practice

16. **Longest common prefix**  
    Input: `["flower", "flow", "flight"]`  
    Output: `fl`

17. **String rotation**  
    Check whether one String is a rotation of another. Example: `ABCD` and `CDAB`.

18. **Run-length encoding**  
    Input: `aaabbccccd`  
    Output: `a3b2c4d1`

19. **Longest substring without repeating characters**  
    Input: `abcabcbb`  
    Output length: `3`

20. **Valid parentheses**  
    Check whether `()[]{}` brackets are balanced. Use a stack.

21. **Group anagrams**  
    Input: `["eat", "tea", "tan", "ate", "nat", "bat"]`  
    Group words that are anagrams.

22. **Most frequent character**  
    Return the character with the highest frequency. Define a deterministic tie rule.

## Required test cases

For relevant problems, test:

- Empty String: `""`
- One character: `"a"`
- Repeated characters: `"aaaa"`
- Mixed case: `"JavaJAVA"`
- Spaces: `"  Java   is fun  "`
- Punctuation: `"A man, a plan, a canal: Panama"`
- No valid result: `"bcdf"`
- Unicode input, if your implementation claims Unicode support.

## Self-review checklist

- [ ] I can explain the approach before coding.
- [ ] I know the time and space complexity.
- [ ] I have tested edge cases.
- [ ] I have avoided unnecessary nested loops.
- [ ] I can explain why I chose an array, map, set, or stack.
- [ ] I can write the solution again without copying.
