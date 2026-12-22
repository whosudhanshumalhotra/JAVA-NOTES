# Assignment 01: Word Frequency Counter

## Objective
Build a console application that reads text and reports how often each word appears.

## Concepts
String methods, `split()`, loops, `Map`, `HashMap`/`TreeMap`, normalisation, input validation.

## Functional requirements
1. Accept a line or multiple lines of text.
2. Normalise words consistently: at minimum, ignore case and strip surrounding punctuation.
3. Count each word.
4. Display total word count and unique word count.
5. Display frequencies in alphabetical order.
6. Display the most frequent word. Define a deterministic tie rule.
7. Handle empty input gracefully.

## Example
Input:
```text
Java is powerful. Java is popular!
```
Expected frequencies:
```text
is       2
java     2
popular  1
powerful 1
```
Total words: `6`; unique words: `4`.

## Suggested design
- `WordFrequencyCounter`: tokenisation and counting logic.
- `TextNormalizer`: normalisation helper.
- `Main`: input/output only.

## Acceptance criteria
- [ ] Case differences do not create separate words.
- [ ] Punctuation does not create false variants.
- [ ] Empty input produces zero counts without crashing.
- [ ] Output ordering is deterministic.
- [ ] Logic is separated from console input/output.

## Extension
Support a file input mode and report the top five words.
