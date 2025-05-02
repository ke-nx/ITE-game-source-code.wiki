import pygame
import random
import uuid  # Import UUID module for generating unique identifiers

# Initialize Pygame
pygame.init()

# Game Constants
WIDTH, HEIGHT = 400, 600
BIRD_X = 50
JUMP_STRENGTH = -10
PIPE_WIDTH = 70

# Colors
WHITE = (255, 255, 255)
PINK = (255, 105, 180)  
BLACK = (0, 0, 0)
RED = (255, 0, 0)  
YELLOW = (255, 255, 0)  
HIGHLIGHT = (255, 0, 0)  

# Create Game Window
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Flappy Bird Clone")

# Load Images
background_img1 = pygame.image.load("city.webp")  
background_img1 = pygame.transform.scale(background_img1, (WIDTH, HEIGHT))

background_img2 = pygame.image.load("day.jpg")  
background_img2 = pygame.transform.scale(background_img2, (WIDTH, HEIGHT))

level_up_bg = pygame.image.load("day.jpg")  
level_up_bg = pygame.transform.scale(level_up_bg, (WIDTH, HEIGHT))

game_over_bg = pygame.image.load("city.webp")  
game_over_bg = pygame.transform.scale(game_over_bg, (WIDTH, HEIGHT))

bird_img = pygame.image.load("bird1.png")  
bird_img = pygame.transform.scale(bird_img, (40, 30))

# Fonts
font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", 20)  
title_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", 30)  
level_up_font = pygame.font.Font("upheavtt.ttf", 40)  
game_over_font = pygame.font.Font("upheavtt.ttf", 50)  

# Difficulty options
difficulties = ["Easy", "Medium", "Hard"]
difficulty_index = 1  

# Difficulty selection screen
def select_difficulty():
    global difficulty_index

    selecting = True
    while selecting:
        screen.blit(level_up_bg, (0, 0))  

        title = title_font.render("Select Difficulty", True, WHITE)
        screen.blit(title, (WIDTH // 2 - 110, 100))

        # Display difficulty options
        for i, difficulty in enumerate(difficulties):
            color = HIGHLIGHT if i == difficulty_index else WHITE
            text = font.render(difficulty, True, color)
            screen.blit(text, (WIDTH // 2 - 50, 200 + i * 60))  

        pygame.display.update()

        # Handle input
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

# Show difficulty selection
select_difficulty()

# Set game variables based on selected difficulty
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
    pipe_speed = 4
    pipe_gap = 120

# Game Variables
bird_y = HEIGHT // 2
bird_velocity = 0
pipes = []
score = 0
passed_pipes = []  
level = 0
level_up_timer = 0
level_up_display = False
game_over = False
high_score = 0

# Function to get player ID
def get_player_id():
    global player_uid
    entering = True
    input_text = ""
    while entering:
        screen.fill(BLACK)

        # Wrap the prompt text if it exceeds screen width
        prompt_text = "Enter Player ID or Press G to Generate:"
        prompt_font_size = 20
        prompt_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", prompt_font_size)
        prompt_lines = []
        while prompt_font.size(prompt_text)[0] > WIDTH - 40:
            split_index = len(prompt_text) // 2
            while prompt_font.size(prompt_text[:split_index])[0] > WIDTH - 40:
                split_index -= 1
            prompt_lines.append(prompt_text[:split_index])
            prompt_text = prompt_text[split_index:]
        prompt_lines.append(prompt_text)

        # Display text
        for i, line in enumerate(prompt_lines):
            prompt_rendered = prompt_font.render(line, True, WHITE)
            screen.blit(prompt_rendered, (WIDTH // 2 - prompt_rendered.get_width() // 2, HEIGHT // 2 - 70 + i * 25))

        # Display the input text
        input_display = font.render(input_text, True, WHITE)
        screen.blit(input_display, (WIDTH // 2 - input_display.get_width() // 2, HEIGHT // 2))

        pygame.display.update()

        # Handle input
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  
                    if input_text.strip():
                        player_uid = input_text.strip()
                    entering = False
                elif event.key == pygame.K_BACKSPACE:  
                    input_text = input_text[:-1]
                elif event.key == pygame.K_g:  
                    player_uid = str(uuid.uuid4())
                    entering = False
                else:  
                    input_text += event.unicode

# Generate identifier
player_uid = str(uuid.uuid4())  
get_player_id()

# Function to Generate New Pipes
def generate_pipe():
    pipe_height = random.randint(100, 400)
    pipes.append([WIDTH, pipe_height]) 

# Function to Display Game Over message
def display_game_over():
    game_over_text = game_over_font.render("GAME OVER", True, RED)
    screen.blit(game_over_text, (WIDTH // 2 - game_over_text.get_width() // 2, HEIGHT // 2 - 100))

    # Display current score and high score
    score_text = font.render(f"Score: {score}", True, WHITE)
    screen.blit(score_text, (WIDTH // 2 - score_text.get_width() // 2, HEIGHT // 2 + 20))

    high_score_text = font.render(f"High Score: {high_score}", True, WHITE)
    screen.blit(high_score_text, (WIDTH // 2 - high_score_text.get_width() // 2, HEIGHT // 2 + 50))

    # Adjust font size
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

# Function to display welcome banner
def display_welcome():
    welcome = True
    while welcome:
        screen.fill(BLACK)
        welcome_text = title_font.render(f"Welcome, {player_uid}!", True, WHITE)
        start_text = font.render("Press ENTER to Start", True, WHITE)
        screen.blit(welcome_text, (WIDTH // 2 - welcome_text.get_width() // 2, HEIGHT // 2 - 50))
        screen.blit(start_text, (WIDTH // 2 - start_text.get_width() // 2, HEIGHT // 2 + 20))
        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  
                    welcome = False

# Function 
def display_scores():
    total_score_text = font.render(f"Total Score: {score}", True, WHITE)
    high_score_text = font.render(f"Highest Score: {high_score}", True, WHITE)
    rank_text = font.render(f"Rank: {'Beginner' if score < 100 else 'Pro'}", True, WHITE) 
    screen.blit(total_score_text, (10, 70))
    screen.blit(high_score_text, (10, 100))
    screen.blit(rank_text, (10, 130))

# Function to handle pause and skip
def handle_pause():
    paused = True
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
                    return True  
    return False

# Show welcome banner
display_welcome()

# Main Game Loop
clock = pygame.time.Clock()
generate_pipe()  

while True:
    if game_over:
        
        if score > high_score:
            high_score = score
        
        
        pipes = []  

        # Display
        screen.blit(game_over_bg, (0, 0))  
        display_game_over()
        pygame.display.update()

       #main menu
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  
                    
                    bird_y = HEIGHT // 2
                    bird_velocity = 0
                    pipes = []  
                    score = 0
                    passed_pipes = []
                    level = 0
                    level_up_timer = 0
                    level_up_display = False
                    game_over = False
                    generate_pipe()  
                if event.key == pygame.K_ESCAPE:  
                    select_difficulty()

    # Change background based on level
    if not game_over:  
        if level < 3:
            screen.blit(background_img1, (0, 0))
        else:
            screen.blit(background_img2, (0, 0))

    # Event Handling
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            exit()
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_SPACE:
                bird_velocity = JUMP_STRENGTH  
            if event.key == pygame.K_p:  
                skip_level = handle_pause()
                if skip_level:
                    level += 1  # Skip to the next level
                    level_up_display = True
                    level_up_timer = pygame.time.get_ticks()

    # Bird Movement
    bird_velocity += gravity
    bird_y += bird_velocity

    # Draw Bird
    screen.blit(bird_img, (BIRD_X, bird_y))

    # Pipe Movement
    if not game_over:  
        for pipe in pipes:
            pipe[0] -= pipe_speed  

   
    if not game_over and pipes and pipes[-1][0] < WIDTH - 200:
        generate_pipe()  

    # Pink color and Black border
    if not game_over:  
        for pipe in pipes:
            pygame.draw.rect(screen, BLACK, (pipe[0], 0, PIPE_WIDTH, pipe[1]))  
            pygame.draw.rect(screen, PINK, (pipe[0] + 2, 2, PIPE_WIDTH - 4, pipe[1] - 2))  
            pygame.draw.rect(screen, BLACK, (pipe[0], pipe[1] + pipe_gap, PIPE_WIDTH, HEIGHT))  
            pygame.draw.rect(screen, PINK, (pipe[0] + 2, pipe[1] + pipe_gap + 2, PIPE_WIDTH - 4, HEIGHT - (pipe[1] + pipe_gap))) 

    # Collision Detection & Scoring 
    if not game_over:
        for pipe in pipes:
            if BIRD_X < pipe[0] + PIPE_WIDTH and BIRD_X + 40 > pipe[0]:
                if bird_y < pipe[1] or bird_y + 30 > pipe[1] + pipe_gap:
                    game_over = True  

            
            if pipe[0] + PIPE_WIDTH < BIRD_X and pipe not in passed_pipes:
                score += 5  
                passed_pipes.append(pipe)

        
        pipes = [pipe for pipe in pipes if pipe[0] > -PIPE_WIDTH]

    # Level up check
    if not game_over:
        new_level = score // 50
        if new_level > level and new_level <= 10:
            level = new_level
            level_up_display = True
            level_up_timer = pygame.time.get_ticks()  

        if level_up_display and pygame.time.get_ticks() - level_up_timer < 3000:  
            level_up_text = level_up_font.render("LEVEL UP", True, YELLOW)
            screen.blit(level_up_text, (WIDTH // 2 - level_up_text.get_width() // 2, HEIGHT // 2))

    # Display Score and Level (only show when not game over)
    if not game_over:
        score_text = font.render(f"Score: {score}", True, WHITE)
        screen.blit(score_text, (10, 10))

        level_text = font.render(f"Level: {level}", True, WHITE)
        screen.blit(level_text, (WIDTH - 100, 10))

        # Display scores and ranks
        display_scores()

    # Update Display
    pygame.display.update()
    clock.tick(30)
