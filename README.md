Algorithm: Sentence Analysis

Start

Set length = 0
Set words = 1
Set vowels = 0

Read character ch

While ch != '.'
    length = length + 1

    If ch == ' '
        words = words + 1
    EndIf

    If ch == 'a' or ch == 'e' or ch == 'i' or ch == 'o' or ch == 'u'
        vowels = vowels + 1
    EndIf

    Read next character ch
EndWhile

Print "Length:", length
Print "Words:", words
Print "Vowels:", vowels

End
