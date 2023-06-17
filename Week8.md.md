# Week 9

## Algorithm Type

* Optimization = AI = math + search
* Hill Climbing
* Genetic Algorithm
* Gradient Descent
* Backpropagation

## Backgammon chess program code, 16*16 chessboard, playing chess into the horizontal axis and vertical axis

```py

import sys
import time

# Board object
class Board:
    def __init__(self, rMax, cMax):
        self.m = [None] * rMax
        self.rMax = rMax
        self.cMax = cMax
        for r in range(rMax):
            self.m[r] = [None] * cMax
            for c in range(cMax):
                self.m[r][c] = '-'

    # Format the board as a string
    def __str__(self):
        b = []
        b.append('  0 1 2 3 4 5 6 7 8 9 a b c d e f')
        for r in range(self.rMax):
            b.append('{:x} {:s} {:x}'.format(r, ' '.join(self.m[r]), r))

        b.append('  0 1 2 3 4 5 6 7 8 9 a b c d e f')
        return '\n'.join(b)

    # Display the board
    def show(self):
        print(str(self))

# Pattern information for checking rows, columns, and diagonals
z9 = [0, 0, 0, 0, 0, 0, 0, 0, 0]
i9 = [-4, -3, -2, -1, 0, 1, 2, 3, 4]
d9 = [4, 3, 2, 1, 0, -1, -2, -3, -4]
z5 = [0, 0, 0, 0, 0]
i2 = i9[2:-2]
d2 = d9[2:-2]

# Check if the pattern (dr, dc) is satisfied at position (r, c)
# dr and dc can represent "vertical | , horizontal - , down diagonal \ , up diagonal /".
def patternCheck(board, turn, r, c, dr, dc):
    for i in range(len(dr)):
        tr = round(r + dr[i])
        tc = round(c + dc[i])
        if tr < 0 or tr >= board.rMax or tc < 0 or tc >= board.cMax:
            return False
        v = board.m[tr][tc]
        if (v != turn):
            return False
    return True

# Check if the player 'turn' has won the game
def winCheck(board, turn):
    win = False
    tie = True
    for r in range(board.rMax):
        for c in range(board.cMax):
            tie = False if board.m[r][c] == '-' else tie
            win = True if patternCheck(board, turn, r, c, z5, i2) else win  # horizontal -
            win = True if patternCheck(board, turn, r, c, i2, z5) else win  # vertical |
            win = True if patternCheck(board, turn, r, c, i2, i2) else win  # down diagonal \
            win = True if patternCheck(board, turn, r, c, i2, d2) else win  # up diagonal /
    if win:
        print('{} wins!'.format(turn))
        sys.exit()

    if tie:
        print('Tie game')
        sys.exit(0)

    return win

# Attack and guard scores for evaluating moves
attackScores = [0, 3, 10, 30, 100, 500]  # 0, 1, 2, 3, 4, 5
guardScores = [0, 2, 9, 25, 90, 400]  # 0, 1, 2, 3, 4, 5
attack = 1
guard = 2

# Calculate the score of a move at position (r, c) for the player 'turn'
def getScore(board, r, c, turn, mode):
    score = 0
    mScores = attackScores if mode == attack else guardScores
    board.m[r][c] = turn
    for start in range(5):
        for len1 in reversed(range(5)):
            length = len1 + 1
            zero = z9[start: start + length]
            inc = i9[start: start + length]
            dec = d9[start: start + length]
            if patternCheck(board, turn, r, c, zero, inc):
                score += mScores[length]  # score for horizontal |
            if patternCheck(board, turn, r, c, inc, zero):
                score += mScores[length]  # score for vertical -
            if patternCheck(board, turn, r, c, inc, inc):
                score += mScores[length]  # score for down diagonal \
            if patternCheck(board, turn, r, c, inc, dec):
                score += mScores[length]  # score for up diagonal /
    if r == 0 or r == board.rMax:
        score = score - 1
    if c == 0 or c == board.cMax:
        score = score - 1
    board.m[r][c] = '-'
    return score

# Handle the turn of a human player
def peopleTurn(board, turn):
    try:
        xy = input('Place {} at: '.format(turn))
        r = int(xy[0], 16)  # Get the row (r) to place the piece
        c = int(xy[1], 16)  # Get the column (c) to place the piece
        if r < 0 or r > board.rMax or c < 0 or c > board.cMax:
            raise Exception('(row, col) out of range!')
        if board.m[r][c] != '-':
            raise Exception('({}{}) is already occupied!'.format(xy[0], xy[1]))
        board.m[r][c] = turn
    except Exception as error:
        print(error)
        peopleTurn(board, turn)

# Handle the turn of the computer player
def computerTurn(board, turn):
    best = {'r': 0, 'c': 0, 'score': -1}
    for r in range(board.rMax):
        for c in range(board.cMax):
            if board.m[r][c] != '-':
                continue
            enemy = 'o' if turn == 'x' else 'x'
            attackScore = getScore(board, r, c, turn, attack)  # attack score
            guardScore = getScore(board, r, c, enemy, guard)   # guard score
            score = attackScore + guardScore
            if r == 8 and c == 8:  # If it's the first move, the computer should play at (8,8)
                score += 1
            if score > best['score']:
                best['r'] = r
                best['c'] = c
                best['score'] = score
    board.m[best['r']][best['c']] = turn  # Place the piece at the highest-scoring position

# Main function to handle the game flow
def playGame(o, x):
    b = Board(16, 16)  # Create the game board
    b.show()            # Show the initial board
    while True:
        if o.upper() == 'P':
            peopleTurn(b, 'o')
        else:
            computerTurn(b, 'o')
        b.show()         # Show the updated board
        winCheck(b, 'o')  # Check if 'o' has won after making the move
        time.sleep(2)
        if x.upper() == 'P':
            peopleTurn(b, 'x')
        else:
            computerTurn(b, 'x')
        b.show()
        winCheck(b, 'x')
        time.sleep(2)  # Pause for 2 seconds between moves

o, x = sys.argv[1], sys.argv[2]  # Get the players for the game
playGame(o, x)
```

Ref : https://github.com/Roy-Roo/ai111b/blob/main/Note/week9.md
