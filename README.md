# BetaZero
BetaZero is an AlphaZero-inspired chess system: a PyTorch policy–value CNN trained by self-play with MCTS, producing move probabilities and position value. It reads a board via an Arduino-driven 8×8 LDR sensor matrix and commands a servo robotic arm to play the selected moves end-to-end. Includes per-square calibration and checkpoint replay tools!!
