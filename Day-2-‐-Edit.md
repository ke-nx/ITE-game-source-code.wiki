DAY 2

import pygame
import random

# Initialize Pygame
pygame.init()

# Game Constants
WIDTH, HEIGHT = 400, 600
BIRD_X = 50
GRAVITY = 0.5
JUMP_STRENGTH = -10
PIPE_WIDTH = 70
PIPE_GAP = 150
PIPE_SPEED = 3

# Colors
WHITE = (255, 255, 255)
GREEN = (0, 255, 0)

# Create Game Window
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Flappy Bird Clone")

# Load Images
background_img = pygame.image.load("city.webp")  # Replace with your background image
background_img = pygame.transform.scale(background_img, (WIDTH, HEIGHT))

bird_img = pygame.image.load("Flappy-Bird-Transparent-PNG.png")  # Replace with your bird image
bird_img = pygame.transform.scale(bird_img, (40, 30))

# Game Variables
bird_y = HEIGHT // 2
bird_velocity = 0
pipes = []
score = 0
font = pygame.font.Font(None, 36)
running = True

# Function to Generate New Pipes
def generate_pipe():
    pipe_height = random.randint(100, 400)
    pipes.append([WIDTH, pipe_height])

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
    bird_velocity += GRAVITY
    bird_y += bird_velocity

    # Draw Bird
    screen.blit(bird_img, (BIRD_X, bird_y))

    # Pipe Movement
    for pipe in pipes:
        pipe[0] -= PIPE_SPEED  # Move pipes left

    # Generate new pipes
    if pipes[-1][0] < WIDTH - 200:
        generate_pipe()

    # Draw Pipes
    for pipe in pipes:
        pygame.draw.rect(screen, GREEN, (pipe[0], 0, PIPE_WIDTH, pipe[1]))  # Top pipe
        pygame.draw.rect(screen, GREEN, (pipe[0], pipe[1] + PIPE_GAP, PIPE_WIDTH, HEIGHT))  # Bottom pipe

    # Collision Detection
    for pipe in pipes:
        if (BIRD_X < pipe[0] + PIPE_WIDTH and BIRD_X + 40 > pipe[0]):
            if bird_y < pipe[1] or bird_y + 30 > pipe[1] + PIPE_GAP:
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

