import pygame
import random

# Initialize Pygame
pygame.init()

# Game Constants
WIDTH, HEIGHT = 400, 600
BIRD_X = 50
JUMP_STRENGTH = -10
PIPE_WIDTH = 70

# Colors
WHITE = (255, 255, 255)
GREEN = (0, 255, 0)
BLACK = (0, 0, 0)
HIGHLIGHT = (255, 0, 0)  # Highlight color for selected difficulty

# Create Game Window
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Flappy Bird Clone")

# Load Images
background_img = pygame.image.load("city.webp")  # Replace with your background image
background_img = pygame.transform.scale(background_img, (WIDTH, HEIGHT))

bird_img = pygame.image.load("Flappy-Bird-Transparent-PNG.png")  # Replace with your bird image
bird_img = pygame.transform.scale(bird_img, (40, 30))

# Font
font = pygame.font.Font(None, 40)

# Difficulty options
difficulties = ["Easy", "Medium", "Hard"]
difficulty_index = 1  # Default to Medium

# Difficulty selection screen
def select_difficulty():
    global difficulty_index

    selecting = True
    while selecting:
        screen.fill(BLACK)

        # Display difficulty options
        for i, difficulty in enumerate(difficulties):
            color = HIGHLIGHT if i == difficulty_index else WHITE
            text = font.render(difficulty, True, color)
            screen.blit(text, (WIDTH // 2 - 50, 200 + i * 50))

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
if difficulty_index == 0:  # Easy Mode
    gravity = 0.6
    pipe_speed = 2
    pipe_gap = 180
elif difficulty_index == 1:  # Medium Mode
    gravity = 0.9
    pipe_speed = 3
    pipe_gap = 150
else:  # Hard Mode
    gravity = 1.2
    pipe_speed = 4
    pipe_gap = 120

# Game Variables
bird_y = HEIGHT // 2
bird_velocity = 0
pipes = []
score = 0

running = True

# Function to Generate New Pipes
def generate_pipe():
    pipe_height = random.randint(100, 400)
    pipes.append([WIDTH, pipe_height])  # Store as a list (mutable), not tuple

# Main Game Loop
clock = pygame.time.Clock()
generate_pipe()  # Generate first pipe

while running:
    screen.blit(background_img, (0, 0))  # Draw Background

    # Event Handling
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_SPACE:
                bird_velocity = JUMP_STRENGTH  # Bird jumps

    # Bird Movement
    bird_velocity += gravity
    bird_y += bird_velocity

    # Draw Bird
    screen.blit(bird_img, (BIRD_X, bird_y))

    # Pipe Movement
    for pipe in pipes:
        pipe[0] -= pipe_speed  # Move pipes left

    # Generate new pipes if list is not empty
    if pipes and pipes[-1][0] < WIDTH - 200:
        generate_pipe()

    # Draw Pipes
    for pipe in pipes:
        pygame.draw.rect(screen, GREEN, (pipe[0], 0, PIPE_WIDTH, pipe[1]))  # Top pipe
        pygame.draw.rect(screen, GREEN, (pipe[0], pipe[1] + pipe_gap, PIPE_WIDTH, HEIGHT))  # Bottom pipe

    # Collision Detection
    for pipe in pipes:
        if BIRD_X < pipe[0] + PIPE_WIDTH and BIRD_X + 40 > pipe[0]: 
            if bird_y < pipe[1] or bird_y + 30 > pipe[1] + pipe_gap:
                running = False  # Collision detected

    # Remove Off-Screen Pipes
    pipes = [pipe for pipe in pipes if pipe[0] > -PIPE_WIDTH]

    # Display Score
    score_text = font.render(f"Score: {score}", True, WHITE)
    screen.blit(score_text, (10, 10))

    # Update Display
    pygame.display.update()
    clock.tick(30)

pygame.quit()
 