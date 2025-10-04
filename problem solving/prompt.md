I am writing a book on competitive programming and the subsection is on Input and Output patterns. I want you to write me output in the latex codeblock. Eg. ```latex response```. In the latex response, you will have to write code snippets as well. Put code snippets in the environment as shown below. 

Template for code snippet: 
"""
\begin{algobox}{<some title to the code snippet>}
\begin{verbatim}

<code snippet here>

\end{verbatim}
\end{algobox}
"""

---------------------------------------------- 



I am writing a book on competitive programming and the spirit of the book is to identify generic patterns in a group of problems. To illustrate this point, consider the following example and motivation. 

Example of Parent Problem and Variants: 
"""

\subsection{Ordering Pattern}

When you are working with a list of numbers or strings or some structure, and you want the elements to be arranged in a particular order, you most likely will use some pattern from this section. The most common type of ordering is \textit{sorting}. For a numeric array $a$, if $a_i \leq a_{i+1} \text{ } \forall i$, the sorting is ascending; and if  $a_i \geq a_{i+1} \text{ } \forall i$, the sorting is descending. \textit{But how do you define the idea of ascending or descending in terms of strings?} The obvious answer would be, if string $a_i$ appears before $a_{i+1}$ in a lexicon \textit{(dictionary)}, $a_i < a_{i+1}$. This is also called as \textbf{\textit{lexicographic sorting}}.

However, I want you to think of \textit{ordering} as generic sorting, where the elements are ordered based on a certain property. Imagine ordering strings not lexicographically but based on their lengths, or sorting points $(x_i, y_i)$ based on their distance from origin. 

During this kind of ordering, you will encounter \textit{ties}: \textit{what to do when two strings are of same length?} There are multiple ways we can break ties. For example, you may then want the strings with the same length to be arranged lexicographically; or by the number of vowels it contains; or they should follow the same sequence in which they appeared in the input. The last criterion is highly studied in sorting algorithms and is called \textit{\textbf{stability}}. The sorting logic is called \textbf{stable} if after ordering, the ties are broken by placing the tied elements in the same order in which they appeared in the input. 
 
\textit{When do I need ordering? What should I look for?} Surely, you can guess that there is no definitive answer to this question. But I can try giving you some rough-and-ready idea. 

Often problems ask for extremes like smallest, largest, closest, farthest, etc. The first usual thought that goes is \textit{can I figure out the answer by picking items in increasing or decreasing order?} There are other techniques that handle these kinds of optimization problems where you look for extremes, most famous being \textit{\textbf{dynamic programming (DP)} (which we will see in future)}. But nobody thinks, or should think, DP straightaway initially. 

The second group of problems wants you to order elements based on a particular property, like sorting strings based on the length. You will understand what I mean here after we solve a couple of problems of this kind. 

The final kind is where sorting is used as an intermediate step, like before \textit{binary search}. We'll see this in the next subsection. 

\begin{quote}
    \textbf{Parent Problem \#2:} Given a list of $n$ integers \textit{(or strings)}, sort them in ascending \textit{(or descending)} order. 
\end{quote}

While you may not appreciate the complexity of this problem just yet, I can tell you that more than 50 years of computer science research has gone into finding the efficient sorting algorithms! We will study sorting algorithms in the next chapter in detail, however more than 90\% of times you'll not need to write a sorting algorithm from scratch. We'll use the one the language provides us. 

In C++, sorting is usually done with the \texttt{sort} function from the \texttt{algorithm} library. The function takes three arguments. 
\[
\texttt{sort(start\_iterator, end\_iterator, comparator);}
\]

An \texttt{iterator} refers to the address \textit{(think generic pointers for people who know C++)}. A \texttt{comparator} is a function that decides how two elements should be compared. \textit{Why do we need it?} Suppose you have list of class objects in C++ and you want to sort them, \textit{how would C++ know how to treat which object element as smaller and which one as bigger?} In that case, you explicitly tell what makes an element rank higher in the ordering. By default, if no comparator is given, \texttt{sort()} arranges elements in ascending order using the operator \texttt{<}. If we want descending order, we can provide a comparator that uses \texttt{>} instead of \texttt{<}. C++ provides \text{ }\texttt{greater<datatype>()} in its STL library. So, \texttt{greater<int>()} is a small function object \textit{(also called a functor)} that returns \texttt{true} if the first integer is greater than the second. We will write custom comparators for the next parent problem. 

\begin{algobox}{Sorting: C++}
\begin{verbatim}
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<int> arr = {5, 3, 9, 1, 7};
    vector<string> names = {"sagar", "amit", "neha", "rohit"};

    sort(arr.begin(), arr.end());      
    for (int x : arr) cout << x << " "; cout << endl; // Output: 1 3 5 7 9
    
    sort(arr.begin(), arr.end(), greater<int>());
    for (int x : arr) cout << x << " "; cout << endl; // Output: 9 7 5 3 1

    sort(names.begin(), names.end());
    for (auto &s : names) cout << s << " "; cout << endl;
    // Output: amit neha rohit sagar

    sort(names.begin(), names.end(), greater<string>());
    for (auto &s : names) cout << s << " "; cout << endl;
    // Output : sagar rohit neha amit
    return 0;
}
\end{verbatim}
\end{algobox}

\begin{algobox}{Sorting: Python}
\begin{verbatim}
arr = [5, 3, 9, 1, 7]
names = ["sagar", "amit", "neha", "rohit"]

arr.sort()               # arr is now [1, 3, 5, 7, 9]
arr.sort(reverse=True)   # arr is now [9, 7, 5, 3, 1]
names.sort()             # names is now [`amit', `neha', `rohit', `sagar']
names.sort(reverse=True) # names is now [`sagar', `rohit', `neha', `amit']
\end{verbatim}
\end{algobox}

\begin{example}
    Given $n$ integers, find the $k^{th}$ smallest element.
\end{example}

\begin{solution}

\begin{quote}
    \textbf{Logic:} Sort the array. Return element on $k-1$ position (because 0-indexing).
\end{quote}

\begin{algobox}{K'th Smallest Element: C++}
\begin{verbatim}
int main() {
    vector<int> arr = {7, 2, 5, 1, 9}; int k = 3;
    
    sort(arr.begin(), arr.end());
    cout << arr[k-1] << endl;  
    return 0;
}
\end{verbatim}
\end{algobox}

\begin{algobox}{K'th Smallest Element: Python}
\begin{verbatim}
arr = [7, 2, 5, 1, 9]
k = 3
arr.sort()
print(arr[k-1])
\end{verbatim}
\end{algobox}
    
\end{solution}


\begin{example}
    Given $n$ integers, find pairs with the smallest difference.
\end{example}


\begin{solution}

\begin{quote}
    \textbf{Logic:} If we sort the array, the smallest difference must occur between two consecutive elements. 
\end{quote}

\begin{algobox}{Smallest Difference Pairs: C++}
\begin{verbatim}
#include <bits/stdc++.h>
using namespace std;

vector<pair<int,int>> smallest_diff_pairs(vector<int>& arr) {
    sort(arr.begin(), arr.end());

    int min_diff = INT_MAX; vector<pair<int,int>> pairs;    
    for (int i = 1; i < arr.size(); i++) {
        int diff = arr[i] - arr[i-1];
        if (diff < min_diff) {
            min_diff = diff; pairs.clear();
            pairs.push_back({arr[i-1], arr[i]});
        } else if (diff == min_diff) 
            pairs.push_back({arr[i-1], arr[i]});
    }
    return pairs;
}
\end{verbatim}
\end{algobox}

\begin{algobox}{}
\begin{verbatim}
int main() {
    vector<int> arr = {4, 2, 9, 12, 7};
    vector<pair<int,int>> res = smallest_diff_pairs(arr);
    for (auto &p : res) cout << "(" << p.first << "," << p.second << ") ";
    // Output: (2,4) (7,9)
    return 0;
}
\end{verbatim}
\end{algobox}

\begin{algobox}{Smallest Difference Pairs: Python}
\begin{verbatim}
def smallest_diff_pairs(arr):
    arr.sort()
    min_diff = float("inf")
    pairs = []
    for i in range(1, len(arr)):
        diff = arr[i] - arr[i-1]
        if diff < min_diff:
            min_diff = diff
            pairs = [(arr[i-1], arr[i])]
        elif diff == min_diff:
            pairs.append((arr[i-1], arr[i]))
    return pairs

print(smallest_diff_pairs([4, 2, 9, 12, 7]))   # [(2, 4), (7, 9)]
\end{verbatim}
\end{algobox}
    
\end{solution}

As we already know that sorting goes beyond just arranging numbers or strings in ascending or descending order. The same sorting template can be modified with a different comparator to solve very different looking problems. In C++, we can define comparator functions separately as normal boolean functions \textit{(or even as function objects)} and then pass them to \texttt{sort}. 

A common confusion when writing comparator functions is, \textit{\textbf{when should I return \texttt{true} and when \texttt{false}?}} The simple rule is your comparator should return \texttt{true} if the first argument should appear \textit{before} the second argument in the final sorted order. 

\begin{quote}
    \textbf{Parent Problem \#3:} Given a list of $n$ strings, sort them in ascending order of their lengths. If there is a tie, the elements should appear in the same order as they appeared in input. In other words, the ordering should be \textit{stable}. 
\end{quote}

The problem is simple and straightforward. However, \texttt{sort()} in C++ is not stable. To force stability manually, we attach the original index of each word as a tiebreaker. If two words have the same length, we compare their indices. The word that appeared earlier in the input also appears earlier in the output.

With Python, we have a pro and a con. The pro is that python sorting function is stable by default. The con is that the \texttt{key } argument in \texttt{sort} or \texttt{sorted} that takes the comparator equivalent of C++, has two behaviours which is tricky to understand at first. 

The first behaviour happens when you pass a mapping for each element. For example, rather than comparing two lengths of strings yourselves and telling which one to place first \textit{(like in C++)}, you map each string to some other integer \textit{, say length,} or something else. Now since Python internally knows how to sort integers \textit{(or strings)}, it will sort based on the mapped integer values that you've provided to it. Usually, we will use this behaviour by mapping each element to some integer or some string. 

But sometimes this mapping is not possible, we actually want a comparator. For instance, you want to decide if $a$ should be kept first or $b$, based on the value of some function $f(a, b)$. Here, to decide the relative ordering, you need both. So mapping each element independently to some integer or string is not the solution. 

In this case, we make a function that takes two elements $a$ and $b$ \textit{(like C++)} that produces three values -1, 0, 1, \textit{(unlike C++'s boolean function)}. -1 means $a$ should be placed before $b$, 1 means $b$ should be placed before $a$. \textit{So, what is 0 for?} This is what makes the sorting algorithm stable. 0 tells python's \texttt{sort} to place elements in order relative to input because they are equal otherwise. Finally, this function must be wrapped in \texttt{cmp\_to\_key()} from \texttt{functools} before passing to \texttt{key} argument. 

\begin{algobox}{Stable Sort Strings By Length: C++}
\begin{verbatim}
#include <bits/stdc++.h>
using namespace std;

bool compare_strings(auto &a, auto &b) {
    if (a.first.size() == b.first.size()) 
        return a.second < b.second;          // stability trick
    return a.first.size() < b.first.size();
}

int main() {
    vector<string> words = {"apple", "dog", "pear", "bat", "grape"};

    vector<pair<string,int>> arr;
    for (int i = 0; i < words.size(); i++) arr.push_back({words[i], i});
    
    sort(arr.begin(), arr.end(), compare_strings);
    for (auto &p : arr) cout << p.first << " "; cout << endl;
    return 0;
}
\end{verbatim}
\end{algobox}

\begin{algobox}{Stable Sort Strings By Length: Python}
\begin{verbatim}
words = ["apple", "dog", "pear", "bat", "grape"]

sorted_words = sorted(words, key=lambda x: len(x))
print(" ".join(sorted_words))
\end{verbatim}
\end{algobox}
\vspace{5pt}

\begin{example}
   Given $n$ strings, order the elements such that rhyming words \textit{(words ending with similar suffixes)} are adjacent. 
\end{example}

\begin{solution}
If you think, \textit{how do we decide if two words rhyme?} We look at the ending letters. Also, with the word \textit{nation}, which word rhymes better: \textit{donation} or \textit{inflection}? Donation. \textit{Why?} Because it is a 6-letter rhyme, and \textit{inflection} is a 4-letter rhyme. So we should keep all 6-letter rhymes together, then 5-letter, then 4-letter, and so on. I hope you are starting to see that we are not looking the ending parts of the strings, but we are looking strings in reverse! When we compare the words by reversing each word, their endings become the beginnings, allowing a standard sort to naturally group rhyming words together. 

\begin{quote}
    \textbf{Logic:} We sort the strings by comparing the reverse of the strings. 
\end{quote}


\begin{algobox}{Rhyming Words Sort: Python}
\begin{verbatim}
words = ["sing", "cat", "ring", "bat", "bring"]
words.sort(key=lambda x: x[::-1])  
print(words)
\end{verbatim}
\end{algobox}

\begin{algobox}{Rhyming Words Sort: C++}
\begin{verbatim}
#include <bits/stdc++.h>
using namespace std;

// Function to reverse a string
string reverse_str(const string &s) {
    string rev = s;
    reverse(rev.begin(), rev.end());
    return rev;
}

bool rhyming_compare(const string &a, const string &b) {
    return reverse_str(a) < reverse_str(b);
}

int main() {
    vector<string> words = {"sing", "cat", "ring", "bat", "bring"};
    
    sort(words.begin(), words.end(), rhyming_compare);
    for (const auto &w : words) cout << w << " "; cout << endl;  
    // Example Output: cat bat sing ring bring

    return 0;
}
\end{verbatim}
\end{algobox}

\end{solution}


\begin{example}
   Given a list of $n$ integers, arrange them such that they form the largest possible number when concatenated. 
   For example, numbers in [6, 98, 7, 9] can be arranged as [9, 98, 7, 6] to form the largest number 99876. 
\end{example}

\begin{solution}
To form the largest number, you naturally want to start with the numbers that begin with bigger digits. But how do you break ties if they begin with same digit, say 9 and 98? The genius here is, we don't compare $a$ and $b$. We should compare $a + b$ and $b + a$, where $+$ is concatenation operation. $9 + 98 \text{ }$ yields $998$ which is bigger than $98 + 9 = 989$. 

\begin{quote}
    \textbf{Logic:} We sort the integers in descending lexicographic order. For any two numbers $a$ and $b$, place $a$ before $b$ if $a+b > b+a$ when treated as strings. Essentially, this is a kind of \textit{descending lexicographic order} adapted for numbers!
\end{quote}

\begin{algobox}{Largest Number Concatenation: C++}
\begin{verbatim}
#include <bits/stdc++.h>
using namespace std;

bool compare(int a, int b) {
    string sa = to_string(a); string sb = to_string(b);
    return sa + sb > sb + sa;
}

int main() {
    vector<int> nums = {6, 98, 7, 9};
    sort(nums.begin(), nums.end(), compare);
    for (int x : nums) cout << x; cout << endl;  // Output: 99876
    return 0;
}
\end{verbatim}
\end{algobox}

\begin{algobox}{Largest Number Concatenation: Python}
\begin{verbatim}
from functools import cmp_to_key

nums = [9, 98, 7, 6]

def compare(a, b):
    sa, sb = str(a), str(b)
    if sa + sb > sb + sa: return -1  # a should come first
    elif sa + sb < sb + sa: return 1   # b should come first
    else: return 0

nums.sort(key=cmp_to_key(compare))
print("".join(map(str, nums)))  # Output: 99876
\end{verbatim}
\end{algobox}

\end{solution}


\begin{table}[h!]
\centering
\caption*{\textbf{Exercise Problem Set 1:} Sorting / Ordering Practice Problems}
\begin{tabular}{lll}
\toprule
\textbf{Problem} & \textbf{Name} & \textbf{Additional Comments} \\
\midrule
% LEETCODE 56 & Merge Intervals & Two pointer method! \\

LEETCODE 179  &  Largest Number &  Amazing Edge Case!\\

% LEETCODE 215 &   Kth Largest Element in an Array &  Partition method!\\

% LEETCODE 378  & Kth Smallest Element in a Sorted Matrix &  Binary Search \\

LEETCODE 561  &  Array Partition I &   \\

LEETCODE 973 &  K Closest Points To Origin &  \\

LEETCODE 1200 &  Minimum Absolute Difference &  \\
\bottomrule
\end{tabular}
\label{tab:sorting_problems}
\end{table}
"""

One thing you must observe is that how problems feel completely different and logic turns out to be non-obviously similar. Now, I am supposed to write a section just on searching in the similar format. 

Current Understanding and Flow:
"""
I need to first tell cases where searching is important. The most obvious pattern is probably to search an element or insertion position. The other possibility is to find boundaries or thresholds, like count the number of elements lying in the range [a, b], maybe upperbound and lowerbounds. Or maybe when we want to optimize guess and check like finding some optima of function, like sqrt of a number using binary search or some other numeric method. I want to cover cases that usually require us to perform binary search. 

However, I want to use the inbuilt binary search function and not the one that I implement custom. If there is a pattern in which I must write my own binary search logic with tweaks, I will let it go for now. 
"""





---------------------------------------------------------


