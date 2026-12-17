[plates.py](https://github.com/user-attachments/files/36513317/plates.py)
def main():
    plate = input("Plate: ").strip().lower()
    if is_valid(plate):
        print("Valid")
    else:
        print("Invalid")



def is_valid(s):
    #tamanho
    if len(s)<2 or len(s)>6:
        return False
    #se começa com str
    if not s[0:2].isalpha():
        return False
    # #divisão da str para ver se e numero
    for i in range(len(s)):
        if s[i].isdigit():
            if not s[i:].isdigit(): #se o primeiro digito pra tras for numero
                return False
            if s[i] == '0': #se o primeiro numero e digito
                return False
            break


    if not s.isalnum():
        return False
    return True





main()
