# Approach:
- no menu screen; ends on collision
- snake struct = {head_x (x), head_y (y), length, bitflag direction} 
  * 1<<0 up, 1<<1 right, 1<<2 down, 1<<3 left
- main event loop: 
  * Updates based on UPDATE_TIME_MS
  * gets user_input (non blocking) ; hands off input_validation to validate_input()
  * handles drawing characters ; screen is updated once
  * player moves in `snake.dir` direction

- validate_input(void): quit, player movement
- snake_transform(snake struct): func to read snake.x and snake.y based upon global user_in var
  * 
- collision_detect(): 
  - not
- debug_bar(void): show debug information; toggle using 'd' // otherwise maybe using program flag "--debug"
  * left: player pos
  * center: loop count
  * right: screen dimentions
