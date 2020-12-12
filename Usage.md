## Usage

The environment works as does any other `gym.Env` environment. Some basic functions:
* `env.reset()`
* `env.step(P)`

  > Where `P` is the policy, in the form of a probability distribution over actions represented as a matrix of shape (8, 8, 73), according to the AlphaZero method:
  > 
  > | Feature         | Planes        |
  > | :-------------- | ------------: |
  > | Queen moves     | 56            |
  > | Knight moves    | 8             |
  > | Underpromotions | 9             |
  > | Total           | 73            |
  > 
  > [Table S2: Action representation used by AlphaZero in Chess and Shogi respectively. The policy is represented by a stack of planes encoding a probability distribution over legal moves; planes correspond to the entries in the table.](https://arxiv.org/pdf/1712.01815.pdf#page=14)
  >
  > *A move in chess may be described in two parts: selecting the piece to move, and then*
  > *selecting among the legal moves for that piece. We represent the policy π(a|s) by a 8 × 8 × 73*
  > *stack of planes encoding a probability distribution over 4,672 possible moves. Each of the 8×8*
  > *positions identifies the square from which to “pick up” a piece. The first 56 planes encode*
  > *possible ‘queen moves’ for any piece: a number of squares [1..7] in which the piece will be*
  > *moved, along one of eight relative compass directions {N, NE, E, SE, S, SW, W, NW}. The*
  > *next 8 planes encode possible knight moves for that piece. The final 9 planes encode possible*
  > *underpromotions for pawn moves or captures in two possible diagonals, to knight, bishop or*
  > *rook respectively. Other pawn moves or captures from the seventh rank are promoted to a queen.*
* `env.observe()` or as an attribute, `env.state`
* `env.legal_move_mask()` (function for masking invalid actions/illegal moves in the provided action policy)
* `env.render(mode = '____')` (valid render modes are `'human'`, for visualizing the board in a pygame window, and `'rgb_array'` for returning the frame as an RGB array)
* `env.close()`