Below is one of the most complicated problems I have solved independently 
without AI or external assistance. It demonstrates my ability to handle 
Graph + Dynamic Programming concepts, implement efficient algorithms, 
and write clean, structured Java code

https://leetcode.com/u/AtulKumarAnand7307/(leetcode account)

**Q1.**(https://leetcode.com/problems/word-ladder/description/)
A transformation sequence from word beginWord to word endWord using a dictionary wordList is a sequence of words beginWord -> s1 -> s2 -> ... -> sk such that:

Every adjacent pair of words differs by a single letter.
Every si for 1 <= i <= k is in wordList. Note that beginWord does not need to be in wordList.
sk == endWord
Given two words, beginWord and endWord, and a dictionary wordList, return the number of words in the shortest transformation sequence from beginWord to endWord, or 0 if no such sequence exists.
Example 1:

Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]
Output: 5
Explanation: One shortest transformation sequence is "hit" -> "hot" -> "dot" -> "dog" -> cog", which is 5 words long.
Example 2:

Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log"]
Output: 0
Explanation: The endWord "cog" is not in wordList, therefore there is no valid transformation sequence.
 

Constraints:

1 <= beginWord.length <= 10
endWord.length == beginWord.length
1 <= wordList.length <= 5000
wordList[i].length == beginWord.length
beginWord, endWord, and wordList[i] consist of lowercase English letters.
beginWord != endWord
All the words in wordList are unique.

**//Code**
class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        HashSet<String> set=new HashSet<>(wordList);
        Queue<String> q=new LinkedList<>();
        q.offer(beginWord);
        if(set.contains(beginWord)){
            set.remove(beginWord);
        }
        int level=0;
        while(!q.isEmpty()){
            int size=q.size();
            for(int i=0;i<size;i++){
                String node=q.poll();
                if(node.equals(endWord)){
                    return level+1;
                }
                List<String> nei=findNei(node,set);
                for(String s:nei){
                    if(set.contains(s)){
                        q.offer(s);
                        set.remove(s);
                    }
                }
            }
            level++;
        }
        return 0;
    }
    public List<String> findNei(String node,HashSet<String> set){
        List<String> res=new ArrayList<>();
        int n=node.length();
        for(int i=0;i<n;i++){
            for(char ch='a';ch<='z';ch++){
                if(ch==node.charAt(i)){
                    continue;
                }
                String newWord=node.substring(0,i)+ch+node.substring(i+1,n);
                if(set.contains(newWord)){
                    res.add(newWord);
                }
            }
        }
        return res;
    }
}
More on my Leetcode account :)
