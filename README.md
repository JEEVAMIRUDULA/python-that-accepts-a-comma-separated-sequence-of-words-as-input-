# python-that-accepts-a-comma-separated-sequence-of-words-as-input-
items = input("Input comma separated sequence of words: ")
words = [word for word in items.split(",")]
print(",".join(sorted(set(words))))

Output:
Input comma separated sequence of words: jeeva,krithisha
jeeva,krithisha

