# rock_paper_scissor_game1
A Rock-Paper-Scissors game implemented using integers, played  for 5 rounds.
"""
game will be played for 5 rounds
Rock + paper -> Rock
Rock + Scissor -> Rock
Scissor + Paper -> Scissor
Same - Samr -> Tie

Rock = 0
Paper = 1
Scissor = 2
"""
import random

score = {
    (0, 0): (0, 0),
    (0, 1): (0, 1),
    (0, 2): (1, 0),
    (1, 0): (1, 0),
    (1, 1): (0, 0),
    (1, 2): (0, 1),
    (2, 0): (0, 1),
    (2, 1): (1, 0),
    (2, 2): (0, 0),
}


choices = ['rock', 'paper', 'scissor']
user_score = 0
program_score = 0

round_num = 0
while round_num < 5:
    print("Round:", round_num + 1)

    user_choice = input("Rock, Paper, Scissor? ").lower()
    if user_choice not in choices:
        print("Invalid choice. Try again.")
        continue
    user_choice_idx = choices.index(user_choice)

    program_choice_idx =random.randint(0,2)
    print("program_choice:",choices[program_choice_idx].capitalize())

    rs = score[(program_choice_idx, user_choice_idx)]
    rus = rs[0]
    rcs =rs[1]
    user_score += rus
    program_score += rcs

    round_num += 1

print("Final score")
print("User:", user_score)
print("program:", program_score)



