file=open("dagbog.txt", "a") #öpnar text file som vi skriver i

keepgoing="y"

while keepgoing=="y":

    print("vad tänker du på?")

    diary=input()

    file.write(diary)

    file.write("\n")

    print("vill du lägga till något mer? y/n")

    keepgoing=input()

file.close()

print("villdu se din dagbok? y/n")

option=input()

if option=="y":

    file = open("dagbog.txt", "r")

    var=file.read()

    print(var)

else:

    print("hejdu")

    quit()