class WordBank:
    def __init__(self):
        self.words = {}

    def add_word(self, word, definition):
        if word in self.words:
            print(f"The word '{word}' is already in the word bank.")
        else:
            self.words[word] = definition
            print(f"The word '{word}' has been added to the word bank.")

    def lookup_word(self, word):
        return self.words.get(word, "This word is not in the word bank.")

    def remove_word(self, word):
        if word in self.words:
            del self.words[word]
            print(f"The word '{word}' has been removed from the word bank.")
        else:
            print(f"The word '{word}' is not in the word bank.")

    def list_words(self):
        return list(self.words.keys())

# 使用範例
word_bank = WordBank()
word_bank.add_word('apple', 'A fruit that is round and typically red or green.')
word_bank.add_word('banana', 'A long curved fruit that has a thick skin and soft sweet flesh.')
print(word_bank.lookup_word('apple'))
word_bank.remove_word('banana')
print(word_bank.list_words())
