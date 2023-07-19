//Spell Checker with Hash Table using Quadratic Probing//
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>

#define HASH_TABLE_SIZE 1000

// Structure for a node in the hash table
typedef struct {
    char word[50];
    bool is_occupied;
} HashNode;

// Function to compute the hash value of a word
unsigned int hash(char* word) {
    unsigned int hash_value = 0;
    for (int i = 0; word[i] != '\0'; i++) {
        hash_value = 31 * hash_value + word[i];
    }
    return hash_value % HASH_TABLE_SIZE;
}

// Function to initialize the hash table
void initializeHashTable(HashNode* hash_table) {
    for (int i = 0; i < HASH_TABLE_SIZE; i++) {
        hash_table[i].is_occupied = false;
    }
}

// Function to insert a word into the hash table
void insertWord(HashNode* hash_table, char* word) {
    unsigned int index = hash(word);
    unsigned int offset = 1;

    while (hash_table[index].is_occupied) {
        if (strcmp(hash_table[index].word, word) == 0) {
            // Word already exists in the dictionary
            return;
        }
        // Quadratic probing to find the next position
        index = (index + offset * offset) % HASH_TABLE_SIZE;
        offset++;
    }

    strcpy(hash_table[index].word, word);
    hash_table[index].is_occupied = true;
}

// Function to check if a word is in the hash table (dictionary)
bool checkWord(HashNode* hash_table, char* word) {
    unsigned int index = hash(word);
    unsigned int offset = 1;

    while (hash_table[index].is_occupied) {
        if (strcmp(hash_table[index].word, word) == 0) {
            // Word found in the dictionary
            return true;
        }
        // Quadratic probing to search the next position
        index = (index + offset * offset) % HASH_TABLE_SIZE;
        offset++;
    }

    // Word not found in the dictionary
    return false;
}

int main() {
    HashNode hash_table[HASH_TABLE_SIZE];
    initializeHashTable(hash_table);

    // Load the dictionary of correctly spelled words into the hash table
    // For simplicity, we add a few sample words.
    insertWord(hash_table, "apple");
    insertWord(hash_table, "banana");
    insertWord(hash_table, "orange");
    // Add more words to build a complete dictionary.

    char document[1000];
    printf("Enter your document:\n");
    fgets(document, sizeof(document), stdin);

    // Tokenize the document into individual words
    char* token = strtok(document, " \n");

    printf("Misspelled words:\n");

    // Check each word in the document against the dictionary
    while (token != NULL) {
        // Convert each word to lowercase for case-insensitive comparison
        for (int i = 0; token[i]; i++) {
            token[i] = tolower(token[i]);
        }

        if (!checkWord(hash_table, token)) {
            printf("%s\n", token);
        }

        // Move to the next word
        token = strtok(NULL, " \n");
    }

    return 0;
}

