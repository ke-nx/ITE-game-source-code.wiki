import pygame
import random
import uuid  


pygame.init()

#Game Constants
WIDTH, HEIGHT = 400, 600
BIRD_X = 50
JUMP_STRENGTH = -10
PIPE_WIDTH = 70

#Colors
WHITE = (255, 255, 255)
PINK = (255, 105, 180)  
BLACK = (0, 0, 0)
RED = (255, 0, 0)  
YELLOW = (255, 255, 0)  
HIGHLIGHT = (255, 0, 0)  


screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Flappy Bird Clone")


background_img1 = pygame.image.load("day.jpg")  
background_img1 = pygame.transform.scale(background_img1, (WIDTH, HEIGHT))

background_img2 = pygame.image.load("city.webp")  
background_img2 = pygame.transform.scale(background_img2, (WIDTH, HEIGHT))

level_up_bg = pygame.image.load("day.jpg")  
level_up_bg = pygame.transform.scale(level_up_bg, (WIDTH, HEIGHT))

game_over_bg = pygame.image.load("day.jpg")  
game_over_bg = pygame.transform.scale(game_over_bg, (WIDTH, HEIGHT))

bird_img_1 = pygame.image.load("bird1.png")  
bird_img_1 = pygame.transform.scale(bird_img_1, (40, 30))

bird_img_2 = pygame.image.load("bird2.png")  
bird_img_2 = pygame.transform.scale(bird_img_2, (40, 30))

#Fonts
font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", 20)  
title_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", 30)  
level_up_font = pygame.font.Font("upheavtt.ttf", 40)  
game_over_font = pygame.font.Font("upheavtt.ttf", 50)  


difficulties = ["Easy", "Medium", "Hard"]
difficulty_index = 1  


game_modes = ["Single Player", "Multiplayer"]
game_mode_index = 0


SHRINKING_PIPE_CHANCE = 0.15  
SHRINKING_GAP_MIN = 60
SHRINKING_GAP_MAX = 180
SHRINKING_GAP_SPEED = 2  


LASER_TARGET_TIME = 60      
LASER_FIRE_TIME = 30        
LASER_COOLDOWN = 120        
LASER_THICKNESS = 8
LASER_COLOR = (255, 0, 0)
LASER_WARNING_COLOR = (255, 255, 0)
LASER_X_START = 0
LASER_X_END = WIDTH

laser_state = "idle"        # "idle", "targeting", "firing"
laser_timer = 0
laser_y = None              # y position to fire at
laser_cooldown_timer = 0


def select_difficulty():
    global difficulty_index

    selecting = True
    while selecting:
        screen.blit(level_up_bg, (0, 0))  

        title = title_font.render("Select Difficulty", True, WHITE)
        screen.blit(title, (WIDTH // 2 - title.get_width() // 2, HEIGHT // 2 - 100))  

        
        for i, difficulty in enumerate(difficulties):
            color = HIGHLIGHT if i == difficulty_index else WHITE
            text = font.render(difficulty, True, color)
            screen.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 2 - 30 + i * 40)) 

        pygame.display.update()

        
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key in (pygame.K_DOWN, pygame.K_s):
                    difficulty_index = (difficulty_index + 1) % len(difficulties)
                if event.key in (pygame.K_UP, pygame.K_w):
                    difficulty_index = (difficulty_index - 1) % len(difficulties)
                if event.key == pygame.K_RETURN:
                    selecting = False


def select_game_mode():
    global game_mode_index

    selecting = True
    while selecting:
        screen.blit(level_up_bg, (0, 0))

        title = title_font.render("Select Game Mode", True, WHITE)
        screen.blit(title, (WIDTH // 2 - title.get_width() // 2, HEIGHT // 2 - 100))

        for i, mode in enumerate(game_modes):
            color = HIGHLIGHT if i == game_mode_index else WHITE
            text = font.render(mode, True, color)
            screen.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 2 - 30 + i * 40))

        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key in (pygame.K_DOWN, pygame.K_s):
                    game_mode_index = (game_mode_index + 1) % len(game_modes)
                if event.key in (pygame.K_UP, pygame.K_w):
                    game_mode_index = (game_mode_index - 1) % len(game_modes)
                if event.key == pygame.K_RETURN:
                    selecting = False  # Proceed to difficulty selection

def select_difficulty_and_mode():
    global difficulty_index, game_mode_index

    selecting = True
    stage = 0  # 0: Difficulty, 1: Game Mode
    while selecting:
        screen.blit(level_up_bg, (0, 0))

        if stage == 0:  # Difficulty selection
            title = title_font.render("Select Difficulty", True, WHITE)
            screen.blit(title, (WIDTH // 2 - title.get_width() // 2, HEIGHT // 2 - 100))

            for i, difficulty in enumerate(difficulties):
                color = HIGHLIGHT if i == difficulty_index else WHITE
                text = font.render(difficulty, True, color)
                screen.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 2 - 30 + i * 40))

        elif stage == 1:  # Game mode selection
            title = title_font.render("Select Game Mode", True, WHITE)
            screen.blit(title, (WIDTH // 2 - title.get_width() // 2, HEIGHT // 2 - 100))

            for i, mode in enumerate(game_modes):
                color = HIGHLIGHT if i == game_mode_index else WHITE
                text = font.render(mode, True, color)
                screen.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 2 - 30 + i * 40))

        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if stage == 0:  # Difficulty selection
                    if event.key in (pygame.K_DOWN, pygame.K_s):
                        difficulty_index = (difficulty_index + 1) % len(difficulties)
                    if event.key in (pygame.K_UP, pygame.K_w):
                        difficulty_index = (difficulty_index - 1) % len(difficulties)
                    if event.key == pygame.K_RETURN:
                        stage = 1  # Proceed to game mode selection
                elif stage == 1:  # Game mode selection
                    if event.key in (pygame.K_DOWN, pygame.K_s):
                        game_mode_index = (game_mode_index + 1) % len(game_modes)
                    if event.key in (pygame.K_UP, pygame.K_w):
                        game_mode_index = (game_mode_index - 1) % len(game_modes)
                    if event.key == pygame.K_RETURN:
                        selecting = False  # Proceed to player ID input


def get_player_id():
    global player_uid
    input_text = ""
    while True:
        # Prompt text
        prompt_text = "Enter Player ID or Press G to Generate:"
        
       
        font_size = 20
        dynamic_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", font_size)
        while dynamic_font.size(prompt_text)[0] > WIDTH - 20:  
            font_size -= 1
            dynamic_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", font_size)

        
        prompt_rendered = dynamic_font.render(prompt_text, True, WHITE)
        input_display = font.render(input_text, True, WHITE)

      
        screen.fill(BLACK)
        screen.blit(prompt_rendered, (WIDTH // 2 - prompt_rendered.get_width() // 2, HEIGHT // 2 - 70))
        screen.blit(input_display, (WIDTH // 2 - input_display.get_width() // 2, HEIGHT // 2))
        pygame.display.update()

       
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN: 
                    if input_text.strip():
                        player_uid = input_text.strip()
                    else:
                        player_uid = str(uuid.uuid4())[:8]  
                    return
                elif event.key == pygame.K_BACKSPACE:  
                    input_text = input_text[:-1]
                elif event.key == pygame.K_g:  
                    player_uid = str(uuid.uuid4())[:8]  
                    return
                else:  # Add character to input
                    input_text += event.unicode


def get_player_ids():
    global player_uid, player_uid_2
    input_text_1 = ""
    input_text_2 = ""
    multiplayer = game_mode_index == 1  # Check if Multiplayer mode is selected
    while True:
        
        prompt_text_1 = "Enter Player 1 ID or Press G to Generate:"
        prompt_text_2 = "Enter Player 2 ID or Press G to Generate:" if multiplayer else ""

     
        font_size = 20
        dynamic_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", font_size)
        while dynamic_font.size(prompt_text_1)[0] > WIDTH - 20:  
            font_size -= 1
            dynamic_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", font_size)

        
        prompt_rendered_1 = dynamic_font.render(prompt_text_1, True, WHITE)
        input_display_1 = font.render(input_text_1, True, WHITE)

       
        screen.fill(BLACK)
        screen.blit(prompt_rendered_1, (WIDTH // 2 - prompt_rendered_1.get_width() // 2, HEIGHT // 2 - 100))
        screen.blit(input_display_1, (WIDTH // 2 - input_display_1.get_width() // 2, HEIGHT // 2 - 70))

        if multiplayer:
            prompt_rendered_2 = dynamic_font.render(prompt_text_2, True, WHITE)
            input_display_2 = font.render(input_text_2, True, WHITE)
            screen.blit(prompt_rendered_2, (WIDTH // 2 - prompt_rendered_2.get_width() // 2, HEIGHT // 2))
            screen.blit(input_display_2, (WIDTH // 2 - input_display_2.get_width() // 2, HEIGHT // 2 + 30))

        pygame.display.update()

        # Handle input
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  
                    if input_text_1.strip():
                        player_uid = input_text_1.strip()
                    else:
                        player_uid = str(uuid.uuid4())[:8]  

                    if multiplayer:
                        if input_text_2.strip():
                            player_uid_2 = input_text_2.strip()
                        else:
                            player_uid_2 = str(uuid.uuid4())[:8]  
                    return
                elif event.key == pygame.K_BACKSPACE:  
                    if multiplayer and input_text_2:
                        input_text_2 = input_text_2[:-1]
                    elif not multiplayer or not input_text_2:
                        input_text_1 = input_text_1[:-1]
                elif event.key == pygame.K_g:  # Generate IDs
                    player_uid = str(uuid.uuid4())[:8]  
                    if multiplayer:
                        player_uid_2 = str(uuid.uuid4())[:8]  
                    return
                else:  
                    if multiplayer and len(input_text_1) >= 1:
                        input_text_2 += event.unicode
                    else:
                        input_text_1 += event.unicode

#Generate identifier
player_uid = str(uuid.uuid4())  
get_player_id()

# Function to Generate New Pipes
def generate_pipe():
    pipe_height = random.randint(100, 400)
    # Always generate normal pipes in level 3 (no shrinking)
    if level == 3:
        pipes.append([WIDTH, pipe_height, False, pipe_gap, 0])
    elif level >= 2:
        pipes.append([WIDTH, pipe_height, True, SHRINKING_GAP_MAX, -SHRINKING_GAP_SPEED])
    else:
        pipes.append([WIDTH, pipe_height, False, pipe_gap, 0])

#Function to Display Game Over message
def display_game_over():
    game_over_text = game_over_font.render("GAME OVER", True, RED)
    screen.blit(game_over_text, (WIDTH // 2 - game_over_text.get_width() // 2, HEIGHT // 2 - 100))

    # Display current score and high score
    score_text = font.render(f"Score: {score}", True, WHITE)
    screen.blit(score_text, (WIDTH // 2 - score_text.get_width() // 2, HEIGHT // 2 + 20))

    high_score_text = font.render(f"High Score: {high_score}", True, WHITE)
    screen.blit(high_score_text, (WIDTH // 2 - high_score_text.get_width() // 2, HEIGHT // 2 + 50))

    #Adjust font size
    uid_font_size = 20
    uid_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", uid_font_size)
    uid_text = f"Player UID: {player_uid}"
    uid_lines = []
    while uid_font.size(uid_text)[0] > WIDTH - 40:  
        split_index = len(uid_text) // 2
        while uid_font.size(uid_text[:split_index])[0] > WIDTH - 40:
            split_index -= 1
        uid_lines.append(uid_text[:split_index])
        uid_text = uid_text[split_index:]
    uid_lines.append(uid_text)

    # Display Player UID in multiple lines
    for i, line in enumerate(uid_lines):
        uid_rendered = uid_font.render(line, True, WHITE)
        screen.blit(uid_rendered, (WIDTH // 2 - uid_rendered.get_width() // 2, HEIGHT // 2 + 80 + i * 25))

    # Display Try Again and Main Menu options
    try_again_text = font.render("Press ENTER to Try Again", True, WHITE)
    main_menu_text = font.render("Press ESC to go to Main Menu", True, WHITE)
    screen.blit(try_again_text, (WIDTH // 2 - try_again_text.get_width() // 2, HEIGHT // 2 + 120))
    screen.blit(main_menu_text, (WIDTH // 2 - main_menu_text.get_width() // 2, HEIGHT // 2 + 160))

# Function to display the welcome banner
def display_welcome_banner():
    global player_uid, player_uid_2, game_mode_index
    welcome = True
    while welcome:
        screen.fill(BLACK)

        # Determine the welcome text based on game mode
        if game_mode_index == 0:  # Single Player
            truncated_player_id = player_uid[:6]  
            welcome_text = f"Welcome, {truncated_player_id}!"
        else:  # Multiplayer
            truncated_player_id_1 = player_uid[:6]  
            truncated_player_id_2 = player_uid_2[:6]  
            welcome_text = f"Welcome, {truncated_player_id_1} and {truncated_player_id_2}!"

        # Dynamically adjust font size to fit the screen
        font_size = 30
        dynamic_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", font_size)
        while dynamic_font.size(welcome_text)[0] > WIDTH - 20:  
            font_size -= 1
            dynamic_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", font_size)

        # Render the welcome text and start text
        welcome_rendered = dynamic_font.render(welcome_text, True, WHITE)
        start_text = font.render("Press ENTER to Start", True, WHITE)

        # Center the text on the screen
        screen.blit(welcome_rendered, (WIDTH // 2 - welcome_rendered.get_width() // 2, HEIGHT // 2 - 50))
        screen.blit(start_text, (WIDTH // 2 - start_text.get_width() // 2, HEIGHT // 2 + 20))

        pygame.display.update()

        # Handle input to proceed
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  # Start the game
                    welcome = False

#Function 
def display_scores():
    total_score_text = font.render(f"Total Score: {score}", True, WHITE)
    high_score_text = font.render(f"Highest Score: {high_score}", True, WHITE)
    rank_text = font.render(f"Rank: {'Beginner' if score < 100 else 'Pro'}", True, WHITE) 
    screen.blit(total_score_text, (10, 70))
    screen.blit(high_score_text, (10, 100))
    screen.blit(rank_text, (10, 130))

#Function to handle pause and skip
def handle_pause():
    paused = True
    skip_level = False
    while paused:
        screen.fill(BLACK)
        pause_text = title_font.render("Game Paused", True, WHITE)
        resume_text = font.render("Press ENTER to Resume", True, WHITE)
        skip_text = font.render("Press S to Skip Level", True, WHITE)
        screen.blit(pause_text, (WIDTH // 2 - pause_text.get_width() // 2, HEIGHT // 2 - 50))
        screen.blit(resume_text, (WIDTH // 2 - resume_text.get_width() // 2, HEIGHT // 2 + 20))
        screen.blit(skip_text, (WIDTH // 2 - skip_text.get_width() // 2, HEIGHT // 2 + 50))
        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  
                    paused = False
                if event.key == pygame.K_s:  
                    skip_level = True
                    paused = False
    return skip_level

#Show game mode selection
select_game_mode()

#Show difficulty selection
select_difficulty()

#Get player IDs based on game mode
get_player_ids()

#Display the welcome banner
display_welcome_banner()

#Set game variables based on selected difficulty
if difficulty_index == 0:  
    gravity = 0.6
    pipe_speed = 2
    pipe_gap = 180
elif difficulty_index == 1:  
    gravity = 0.9
    pipe_speed = 3
    pipe_gap = 150
else:  
    gravity = 1.2
    pipe_speed = 5  # Increase pipe speed for hard
    pipe_gap = 90   # Decrease pipe gap for hard

#Game Variables
bird_y_1 = HEIGHT // 2
bird_velocity_1 = 0
bird_y_2 = HEIGHT // 2
bird_velocity_2 = 0
pipes = []
score_1 = 0
score_2 = 0
passed_pipes = []
level = 0
level_up_timer = 0
level_up_display = False
game_over = False
high_score = 0

#Fade transition variables
fade_transition = False
fade_start_time = 0
FADE_DURATION = 1000  # milliseconds
fade_from_bg = None
fade_to_bg = None

#Function to reset game variables
def reset_game():
    global bird_y_1, bird_velocity_1, bird_y_2, bird_velocity_2, pipes, score_1, score_2, passed_pipes, level, level_up_timer, level_up_display, game_over
    bird_y_1 = HEIGHT // 2
    bird_velocity_1 = 0
    bird_y_2 = HEIGHT // 2
    bird_velocity_2 = 0
    pipes = []
    score_1 = 0
    score_2 = 0
    passed_pipes = []
    level = 0
    level_up_timer = 0
    level_up_display = False
    game_over = False
    generate_pipe()

#Function to Display Game Over Screen
def display_game_over_screen():
    global game_over, high_score

    # Update high score
    if score_1 > high_score:
        high_score = score_1
    if game_mode_index == 1 and score_2 > high_score:
        high_score = score_2

    while game_over:
        # Display Game Over Background
        screen.blit(game_over_bg, (0, 0))

        # Display "GAME OVER" text
        game_over_text = game_over_font.render("GAME OVER", True, RED)
        screen.blit(game_over_text, (WIDTH // 2 - game_over_text.get_width() // 2, HEIGHT // 2 - 100))

        # Display current score and high score
        score_text = font.render(f"Score: {score_1}", True, WHITE)
        screen.blit(score_text, (WIDTH // 2 - score_text.get_width() // 2, HEIGHT // 2 - 20))
        high_score_text = font.render(f"High Score: {high_score}", True, WHITE)
        screen.blit(high_score_text, (WIDTH // 2 - high_score_text.get_width() // 2, HEIGHT // 2 + 20))

        # Display options for "Play Again" and "Main Menu"
        play_again_text = font.render("Press ENTER to Play Again", True, WHITE)
        main_menu_text = font.render("Press ESC to Main Menu", True, WHITE)
        screen.blit(play_again_text, (WIDTH // 2 - play_again_text.get_width() // 2, HEIGHT // 2 + 80))
        screen.blit(main_menu_text, (WIDTH // 2 - main_menu_text.get_width() // 2, HEIGHT // 2 + 120))

        pygame.display.update()

        #"Play Again" or "Main Menu"
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  
                    reset_game()
                    game_over = False
                elif event.key == pygame.K_ESCAPE:  
                    select_game_mode()
                    select_difficulty()
                    reset_game()
                    game_over = False

#Main Game Loop
clock = pygame.time.Clock()
generate_pipe()

while True:
    if game_over:
        display_game_over_screen()
    else:
        # Fade transition logic
        if fade_transition:
            now = pygame.time.get_ticks()
            elapsed = now - fade_start_time
            if elapsed >= FADE_DURATION:
                fade_transition = False
                # Draw new background fully
                screen.blit(fade_to_bg, (0, 0))
            else:
                # Blend backgrounds
                alpha = int(255 * (elapsed / FADE_DURATION))
                temp_bg = fade_to_bg.copy()
                temp_bg.set_alpha(alpha)
                screen.blit(fade_from_bg, (0, 0))
                screen.blit(temp_bg, (0, 0))
        else:
            # Change background based on level
            if level < 3:
                screen.blit(background_img1, (0, 0))
            else:
                screen.blit(background_img2, (0, 0))

        #Event Handling
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_SPACE:  #Player 1 jump
                    bird_velocity_1 = JUMP_STRENGTH
                if game_mode_index == 1 and event.key == pygame.K_w:  #Player 2 jump
                    bird_velocity_2 = JUMP_STRENGTH
                if event.key == pygame.K_p:  #Pause the game
                    skip = handle_pause()
                    if skip:
                        # Advance to next level
                        new_level = max(score_1, score_2) // 50 + 1
                        if new_level <= 10:
                            # Set score to just reach the next level
                            score_1 = new_level * 50
                            if game_mode_index == 1:
                                score_2 = new_level * 50
                            # Start fade transition if crossing to level 3
                            if level < 3 and new_level >= 3:
                                fade_transition = True
                                fade_start_time = pygame.time.get_ticks()
                                fade_from_bg = background_img1
                                fade_to_bg = background_img2
                            level = new_level
                            level_up_display = True
                            level_up_timer = pygame.time.get_ticks()
                        # Clear pipes to avoid instant collision
                        pipes.clear()
                        generate_pipe()
                        passed_pipes.clear()

        # Bird Movement
        bird_velocity_1 += gravity
        bird_y_1 += bird_velocity_1
        if game_mode_index == 1:  #Multiplayer
            bird_velocity_2 += gravity
            bird_y_2 += bird_velocity_2

        # Draw Birds
        screen.blit(bird_img_1, (BIRD_X, bird_y_1))  # Player 1 bird
        if game_mode_index == 1:  # Multiplayer
            screen.blit(bird_img_2, (BIRD_X + 50, bird_y_2))  # Player 2 bird

        # Laser logic for level 3 (target and fire at player's last position, occasionally)
        if level == 3:
            if laser_state == "idle":
                laser_cooldown_timer += 1
                if laser_cooldown_timer >= LASER_COOLDOWN:
                    # Start targeting
                    laser_state = "targeting"
                    laser_timer = 0
                    # Target player 1's current y center
                    laser_y = int(bird_y_1 + 15)
                    laser_cooldown_timer = 0
            elif laser_state == "targeting":
                laser_timer += 1
                # Draw warning line at target position
                pygame.draw.line(screen, LASER_WARNING_COLOR, (LASER_X_START, laser_y), (LASER_X_END, laser_y), 2)
                if laser_timer >= LASER_TARGET_TIME:
                    laser_state = "firing"
                    laser_timer = 0
            elif laser_state == "firing":
                laser_timer += 1
                # Draw active laser
                pygame.draw.line(screen, LASER_COLOR, (LASER_X_START, laser_y), (LASER_X_END, laser_y), LASER_THICKNESS)
                # Laser collision detection
                bird1_rect = pygame.Rect(BIRD_X, bird_y_1, 40, 30)
                laser_rect = pygame.Rect(LASER_X_START, laser_y - LASER_THICKNESS // 2, LASER_X_END, LASER_THICKNESS)
                if bird1_rect.colliderect(laser_rect):
                    game_over = True
                if game_mode_index == 1:
                    bird2_rect = pygame.Rect(BIRD_X + 50, bird_y_2, 40, 30)
                    if bird2_rect.colliderect(laser_rect):
                        game_over = True
                if laser_timer >= LASER_FIRE_TIME:
                    laser_state = "idle"
                    laser_timer = 0
                    laser_y = None

        # Pipe Movement & Shrinking Gap Animation
        for pipe in pipes:
            pipe[0] -= pipe_speed
            if pipe[2] and level != 3:  # is_shrinking, but not in level 3
                # Animate the gap
                pipe[3] += pipe[4]
                if pipe[3] <= SHRINKING_GAP_MIN or pipe[3] >= SHRINKING_GAP_MAX:
                    pipe[4] *= -1  # Reverse direction

        if pipes and pipes[-1][0] < WIDTH - 200:
            generate_pipe()

        # Draw Pipes (skip shrinking animation for level 3)
        for pipe in pipes:
            gap = pipe[3]
            pygame.draw.rect(screen, BLACK, (pipe[0], 0, PIPE_WIDTH, pipe[1]))
            pygame.draw.rect(screen, PINK, (pipe[0] + 2, 2, PIPE_WIDTH - 4, pipe[1] - 2))
            pygame.draw.rect(screen, BLACK, (pipe[0], pipe[1] + gap, PIPE_WIDTH, HEIGHT))
            pygame.draw.rect(screen, PINK, (pipe[0] + 2, pipe[1] + gap + 2, PIPE_WIDTH - 4, HEIGHT - (pipe[1] + gap)))
            # Optionally, visually indicate shrinking pipes
            if pipe[2] and level != 3:
                pygame.draw.rect(screen, YELLOW, (pipe[0], pipe[1] + gap//2 - 5, PIPE_WIDTH, 10), 2)

        # Collision Detection & Scoring
        for pipe in pipes:
            gap = pipe[3]
            # Player 1 collision
            if BIRD_X < pipe[0] + PIPE_WIDTH and BIRD_X + 40 > pipe[0]:
                if bird_y_1 < pipe[1] or bird_y_1 + 30 > pipe[1] + gap:
                    game_over = True  # Trigger game over when Player 1 hits a pipe
            # Player 2 collision (if multiplayer)
            if game_mode_index == 1 and BIRD_X + 50 < pipe[0] + PIPE_WIDTH and BIRD_X + 90 > pipe[0]:
                if bird_y_2 < pipe[1] or bird_y_2 + 30 > pipe[1] + gap:
                    game_over = True  # Trigger game over when Player 2 hits a pipe
            # Scoring
            if pipe[0] + PIPE_WIDTH < BIRD_X and pipe not in passed_pipes:
                score_1 += 5
                if game_mode_index == 1:
                    score_2 += 5
                passed_pipes.append(pipe)

        # Level up check
        new_level = max(score_1, score_2) // 50
        if new_level > level and new_level <= 10:
            # Start fade transition if crossing to level 3
            if level < 3 and new_level >= 3:
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img1
                fade_to_bg = background_img2
            level = new_level
            level_up_display = True
            level_up_timer = pygame.time.get_ticks()

        if level_up_display and pygame.time.get_ticks() - level_up_timer < 3000:
            level_up_text = level_up_font.render("LEVEL UP", True, YELLOW)
            screen.blit(level_up_text, (WIDTH // 2 - level_up_text.get_width() // 2, HEIGHT // 2))

        #Display Scores, Level, and Player ID
        truncated_player_id = player_uid[:6]  # Truncate Player ID to 6 characters
        player_id_text = font.render(f"Player ID: {truncated_player_id}", True, WHITE)
        score_text = font.render(f"Score: {score_1}", True, WHITE)
        high_score_text = font.render(f"High Score: {high_score}", True, WHITE)
        level_text = font.render(f"Level: {level}", True, WHITE)

        #Top-left corner: Player ID and Score
        screen.blit(player_id_text, (10, 10))
        screen.blit(score_text, (10, 40))

        # op-right corner: High Score and Level
        screen.blit(high_score_text, (WIDTH - high_score_text.get_width() - 10, 10))
        screen.blit(level_text, (WIDTH - level_text.get_width() - 10, 40))

    #Update Display
    pygame.display.update()
    clock.tick(30)
