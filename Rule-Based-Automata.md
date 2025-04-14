# Overview
A graph-based optimization program that pareses and applies rules to sequences of tokens based on provided metrics with detecting and avoiding circular replacement rules. This is the rule based engine (RBE) but using graph. 

# Difference 
1. Construct a graph to represent the entire database
2. Allow matching against the entire database at the same time with better time complexity 
4. Applies optimal replacements based on metrics 
3. Prevent circular rules 

# Implementation 
    Need to know the types of input variables for each rule
    Parse Given Databases
        Accept databases as args
        Open each database
        Add each clause one-by-one
            Make sure to prevent circular rules
            For each clause smaller than its replacement, see if it matches with any tokens of the replacement
                If there is a match, ignore this clause
        Accept list of tokens as input to optimize
    Optimization
        Given a list of tokens as input,
        Starting at each token of the input,
        Follow down the tree as far as possible, consuming as many tokens as possible
        Once out of matches or reaching the end of the input string, see if there is a replacement at the current node
            While there is no replacement at the current node, go back up the graph by 1 node
            If you reach the head of the tree and there is no replacement, continue to the next starting point
            If there is ever a replacement, replace the matched tokens with the replacement and move the starting index to after the replacement's end
        If there were any replacements made in the list, rerun through the list again (back to step 2)

# Usage
`python3 rba_v2.py `

# Rule Database
    -"token1 token2 token3"~metric0:metric1=...;
    -"a"~2 = "a b"~1;
    -"a b c"~2:1 = "chill guy"~1:2;
    -"guy d"~2:1 = "extra chill"~1:2;
    -"if else if"~3;