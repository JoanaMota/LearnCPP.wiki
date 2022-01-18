# [Trie](https://www.interviewcake.com/concept/java/trie)

**Time complexity** : `O(m)` -> `m` is the key length

**Space complexity** : `O(1)`


A **Trie** is a special tree that can compactly store strings. 

A Trie is more efficient than a hash table in the following operations :
- finding all keys with a common prefix.
- enumerating a dataset of strings in lexicographical order.

Also a Trie could use less space compared to Hash Table when storing many keys with the same prefix. In this case using trie has only `O(m)` time complexity, where `m` is the key length.

```cpp
struct Node
{
    Node *kids[26];
    bool isWord = false;

    bool containsKey(char ch)
    {
        return (kids[ch - 'a'] != NULL);
    }

    void put(char ch, Node *node)
    {
        kids[ch - 'a'] = node;
    }

    void setEnd()
    {
        isWord = true;
    }

    bool isEnd()
    {
        return isWord;
    }

    Node *get(char ch)
    {
        return kids[ch - 'a'];
    }
};

class Trie
{
private:
    Node *m_root;

public:
    Trie()
    {
        m_root = new Node();
    }

    void insert(std::string word)
    {
        Node *node = m_root;
        for (int i = 0; i < word.size(); i++)
        {
            if (!node->containsKey(word[i]))
            {
                node->put(word[i], new Node());
            }
            node = node->get(word[i]);
        }

        node->setEnd();
    }

    bool search(std::string word)
    {
        Node *node = m_root;
        for (int i = 0; i < word.size(); i++)
        {
            if (!node->containsKey(word[i]))
            {
                return false;
            }
            node = node->get(word[i]);
        }
        if (node->isEnd())
        {
            return true;
        }
        return false;
    }

    bool startsWith(std::string prefix)
    {
        Node *node = m_root;
        for (int i = 0; i < prefix.size(); i++)
        {
            if (!node->containsKey(prefix[i]))
            {
                return false;
            }
            node = node->get(prefix[i]);
        }
        return true;
    }
};
```
 