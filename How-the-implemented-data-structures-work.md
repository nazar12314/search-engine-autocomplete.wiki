## Implemented data structures

In this project, we implemented two tree-type data structures - Prefix tree (a general form of Trie) and Suffix tree (compressed from of Trie)

### Prefix tree

The prefix tree of Trie is a tree constructed to work with strings. It is a tree where every node is a single letter.

#### To create a Prefix tree
```python
tree = Trie()
```
#### After we can insert some words into it
```python
tree.insert("and")
tree.insert("ant")
tree.insert("cat")
```
#### At this point our tree looks like this
                        "t"
          "a" -> "n" -> 
                        "d"              
    root -> 

          "c" -> "a" -> "t"
                      
#### Search in a Trie
To search, we write a query 
```python
tree.search("a") ## "a" is a query
```
Result:
```shell
["and", "ant"]
```

### Suffix tree
A suffix tree is a compressed trie containing all the suffixes of the given text.

Each node contains two values: the index of suffix from the original text and the length of that suffix.

For example, if text is "Ukraine", then node with suffix "ine" would look like (4, 3). 4 - index of "i", 3 - length of "ine".
#### To create a suffix tree from text "banana"
```python
tree = SuffixTree("banana")
```
#### Tree would look like
```
             "0"
      "na" -> 
             "na0"              
root ->
      "0"
      "banana0"
            "0"
      "a" ->
                   "0"
            "na" ->
                   "na0"
```
0 represents the end of a line.

In fact, we do not store strings, but a pair of numbers, as was written above. This is just for visualization.
#### Search word in a tree
```python
tree.search_pattern("na")
```
#### Result
```shell
[4, 2] # "na" is on position 2 and 4
```

### Example of text search

https://user-images.githubusercontent.com/59284695/172040783-3b3a59dd-5724-499b-b492-9cb7d7457717.mov

### Example of autocomplete

https://user-images.githubusercontent.com/59284695/172040839-a8b44f15-c17e-475d-bc3e-e7e006bb7068.mov

The program consists of two parts:
 - Backend (All logic of the project, including trees representation and server. All the code implemented with python, server runs using Flask)
 - Frontend (Visualisation of the project. Implemented using react js.)