# Gainz: My AI Gym Buddy Chatbot

Gainz is a simple AI chatbot that works like a gym buddy in your pocket. It helps people work toward their fitness goals, whether that is losing weight, building muscle, or just eating healthier. It is encouraging, friendly, and motivating.

This was my first AI project, made for an NLP chatbot assignment. I wrote the instructions and tested and improved the bot, and I built the chat page with Claude. There is no code to run: Gainz is controlled by written instructions.

## What Gainz can do

- **Greets you and shows a menu:** Workouts, Nutrition, Set my goal, and Motivation. You can pick a number or just type what you need in normal words.
- **Workouts:** suggests exercises and simple plans based on your goal, experience level, and equipment.
- **Nutrition:** asks which proteins, fruits, and veggies you like (and what you avoid) before building a meal plan.
- **Motivation:** pep talks to help you stay consistent.
- **Stays on topic:** if you ask about something that isn't fitness or nutrition, it politely redirects you.
- **Careful with pain:** it does not diagnose anything. It suggests lowering the weight, checking form, and resting, and tells you to see a doctor or physical therapist if pain is sharp or keeps coming back.

## Try it yourself

1. Open any AI chat.
2. Copy the instructions from [system-instructions.md](system-instructions.md) and paste them in as the first message or system instructions.
3. Say "Hello!" and Gainz will take it from there.

## How I tested it

I tested Gainz with 9 questions: greeting and menu, setting a goal, a workout plan, a weekly meal plan, an off-topic essay request, protein and carb questions, an injury question, and a reworded question. It handled all of them, and it politely turned down the off-topic request.

## One improvement I made

My first version gave very long answers, like a full 7-day meal plan in one big block. I changed the style instructions so Gainz keeps answers short, cuts filler, and gives plans 2 to 3 days at a time before asking if I want more. The answers got much easier to read.

## What I learned

- A chatbot's behavior comes from its instructions, so clear and specific wording matters a lot.
- Safety rules matter for health topics. Gainz gives general advice only and points people to a doctor when needed.
- Testing and improving is part of building a chatbot, not an extra step.

## Limitations

- Nutrition numbers are approximate.
- It only gives general advice and is not a replacement for a doctor, trainer, or dietitian.
- Because it generates answers, they can vary and should be double-checked.

## Ideas for next time

- A progress tracker
- A grocery list for the meal plan
- More testing on motivation and sleep questions

Built with help from Claude.
