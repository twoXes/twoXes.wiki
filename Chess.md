> Although in chess there is no known simple and exact evaluating function f(P), and
probably never will be because of the arbitrary and complicated nature of the rules of the
game, it is still possible to perform an approximate evaluation of a position. -- [Claude Shannon](http://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf)

# QBitBoard

Square Centric Board Representation 

|a1a2a3a4a5a6a7a8 b1b2b3b4b5b6b7b8 c1c2c3c4c5c6c7c8 d1d2d3d4d5d6d7d8 e1e2e3e4e5e6e7e8 f1f2f3f4f5f6f7f8 g1g2g3g4g5g6g7g8 h1h2h3h4h5h6h7h8 >

**Empty Quantum Board**

8x8

|00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 > 

**Starting Position**

[Fen](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation) Notation:
  * rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1

|11000000 11000000 11000000 11000000 11000000 11000000 11000000 11000000 >  

```rust

enum Pieces {
  WhitePawn,
  WhiteKnight,
  WhiteBishop,
  WhiteRook,
  WhiteQueen,
  WhiteKing,
  BlackPawn,
  BlackKnight,
  BlackBishop,
  BlackRook,
  BlackQueen,
  BlackKing
}
```

[CCRL Blitz](https://ccrl.chessdom.com/ccrl/404/) - The state of blitz computer chess 

(2020) [A Monty Carlo Tree Search Framework for Quantum Circuit Transformation](https://arxiv.org/pdf/2008.09331.pdf)

(2015) [Tree Search and Quantum Computation](https://arxiv.org/pdf/1502.01951.pdf) 

(2008) [Quantum Algorithms for Evaluating MIN-MAX Trees Presentation](http://www.kecl.ntt.co.jp/tqc/2008/doc/program/TQC2008-Min-Max-presentation.pdf)

(2005) [Quantum Search Algorithms](https://arxiv.org/pdf/quant-ph/0504012.pdf) 

(1950) [Programming a Computer for Playing Chess - Claude Shannon](http://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf)

Claude Shannon [on Chess](http://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf):
> A chess "position" may be defined to include the following data: -
 * > (1)A statement of the positions of all pieces on the board.
 * > (2)A statement of which side, White or Black, has the move.
 * > (3)A statement as to whether the king and rooks have moved. This is important
since by moving a rook, for example, the right to castle of that side is forfeited.
 * > (4)A statement of, say, the last move. This will determine whether a possible en
passant capture is legal, since this privilege if forfeited after one move.
 * > (5)A statement of the number of moves made since the last pawn move or capture.
This is important because of the 50 move drawing rule.
For simplicity, we will ignore the rule of draw after three repetitions of a position

[Generating Legal Chess Moves Efficiently](https://peterellisjones.com/posts/generating-legal-chess-moves-efficiently/)
