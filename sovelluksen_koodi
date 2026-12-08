avunpyynnot = ["Aino tarvitsee lääkeapua", "Matti tarvitsee kotiapua"]

while True:
    print("\n( ICACO )")
    print("1. Näytä avunpyynnöt")
    print("2. Lisää avunpyyntö")
    print("3. Poista avunpyyntö")
    print("0. Lopeta")

    toiminto = input("Valitse toiminto: ")

    if toiminto == "1":
        print("\nAvunpyynnöt:")
        for pyynto in avunpyynnot:
            print("\n-", pyynto)

    elif toiminto == "2":
        uusi_pyynto = input("Kirjoita uusi avunpyyntö: ")
        avunpyynnot.append(uusi_pyynto)
        print("Avunpyyntö lisätty.")

    elif toiminto == "3":
        print("\nAvunpyynnöt:")
        for numero, pyynto in enumerate(avunpyynnot, start=1):
            print(numero,".", pyynto)

        numero = int(input("Anna poistettavan avunpyynnön numero: "))
        avunpyynnot.pop(numero - 1)
        print("Avunpyyntö poistettu.")

    elif toiminto == "0":
        print("\nKiitos ja ensikertaan!")
        break

    else:
        print("Virheellinen valinta.")
