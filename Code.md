* Fist we must import the list/ file we want to shift. 

flags = open(sys.argv[1],"r")
wordlist = open("/usr/share/wordlists/fasttrack.txt","r")

with open("/usr/share/wordlists/fasttrack.txt") as w:
	words = w.read().splitlines()



* Use a for loop to count the all of the  characters. 
 # traverse text
    for i in range(len(text)):
        char = text[i]## # 


* If statement for the upper case characters it must forgoe a formula in order to change its flag. 
if (char.isalpha()):
            #char = char.upper()
            # Encrypt uppercase characters
            if (char.isupper()):
                result += chr((ord(char) + s-65) % 26 + 65)


* Else statement Lower case characters also will have the own formulas

 else:
                result += chr((ord(char) + s - 97) % 26 + 97)


* Return the char
else:
            result += char

    return result

* The flags are now going to be listed into the appropriate word arrangement

for f in flags:
	rand_string = ""
	f = f.rstrip("\n")
	for w in range(0,5):
		rand_string += words[randrange(len(words))] + " "
	s = randrange(25) + 1
	text = rand_string + f

* The is now the final return of caesarShift 

print(f+','+enc_text+','+'Caesar '+str(s))
 

