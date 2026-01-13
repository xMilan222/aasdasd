import random
import os
import time

def numguesser():
    PLAYING = 1
    zakres = int(input('Wprowadź do jakiej liczby chcesz zgadywać: '))
    losowa = random.randint(1, zakres)
    
    liczba_prob = 0 

    while PLAYING == 1:
        if liczba_prob < 3:
            wybor = int(input("Zgadnij liczbę: ")) 

            if wybor == losowa:
                print(f"Zgadłeś ukrytą liczbę! To liczba: {losowa}")
                PLAYING = 0
            else:
                liczba_prob += 1
                print(f"Pozostało Ci prób: {3 - liczba_prob}")
        else:
            print("Nie udało Ci się zgadnąć .")
            print(f"Ukryta liczba to: {losowa}")
            PLAYING = 0


def color_text(text, color="RED"):
    colors = {
        "BLUE": '\033[94m',
        "CYAN": '\033[96m',
        "GREEN": '\033[92m',
        "ORANGE": '\033[93m',
        "RED": '\033[91m'
    }
    return '\033[91'+text+'\033[0m'

def color_text(text, color="RED"):
    if color == "RED":
        return '\033[91m' + text + '\033[0m'
    elif color == "BLUE":
        return '\033[94m' + text + '\033[0m'
    else:
        return text



print(color_text("Przykładowy tekst", "RED"))


WIDTH = 20
HEIGHT = 10

snake = [(5, 5), (5, 4), (5, 3)]
direction = "d"

food = (random.randint(0, HEIGHT-1), random.randint(0, WIDTH-1))
superfood = (random.randint(0, round((HEIGHT - 1) / 2)), random.randint(0, round(WIDTH / 2)))


def render_board(HEIGHT=HEIGHT, WIDTH=WIDTH):
    for y in range(HEIGHT):
        for x in range(WIDTH):
            if (y, x) == food:
                print(color_text("@"), end="")
            elif (y, x) == superfood:
                print(color_text("$", "BLUE"), end="")
            elif (x, y) in snake:
                print("#", end="")
            else:
                print(" ", end="")
        print()


def draw():
    os.system("cls" if os.name == "nt" else "clear")
    render_board()


def losuj_super_jedzenie(jedzenie, procent):
    if random.randint(1, 100) <= procent:
        return food
    return None

while True:
    draw()
    print("Sterowanie w/s/a/d + Enter")

    move = input ("Ruch: ").lower()
    if move in ["w", "s", "a","d"]:
        direction = move

        head_y, head_x = snake[0]

        if direction == "w":
            head_y -= 1
        if direction == "s":
            head_y += 1
        if direction == "a":
            head_x -= 1 
        if direction == "d":
            head_x += 1

        new_head = (head_y, head_x)

        # kolizje

        if (
            head_x < 0 or head_x >= WIDTH or
            head_y < 0 or head_y >= HEIGHT or
            new_head in snake
        ):
            draw()
            print("GAME OVER!")
            break

        snake.insert(0, new_head)

        if new_head == food:
            food = (random.randint(0, HEIGHT-1), random.randint(0, WIDTH-1))
        else:
            snake.pop()

        time.sleep(0.1)
