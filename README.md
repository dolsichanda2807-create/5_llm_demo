# 5_llm_demo
import streamlit as st
from langchain_groq import ChatGroq
from langchain_core.prompts import PromptTemplate

# Groq LLM
llm = ChatGroq(groq_api_key="API KEY",
               model="openai/gpt-oss-20b")

# Prompt Template
prompt_temp = PromptTemplate(
    input_variables=[
        "goal",
        "days",
        "minutes",
        "equipment",
        "constraints"
    ],
    template="""
You are a certified fitness planner.

Provide safe, practical workout routines.
Do not give medical advice.

Create a 7-day workout plan.

Goal: {goal}
Days/week: {days}
Minutes/day: {minutes}
Equipment: {equipment}
Constraints/Injuries: {constraints}

Requirements:
- Each day must include:
  1. Warm-up (5–10 minutes)
  2. Main workout
  3. Cooldown/stretching/breathing

- Respect total workout duration per day.
- Include at least one mobility day if goal is not mobility.
- Add Week-2 progression suggestions.
- End with a short safety disclaimer.
"""
)

# Streamlit UI
st.title("Personal Workout Planner")

goal = st.selectbox(
    "Fitness goal",
    ["General fitness", "Weight loss", "Muscle gain", "Mobility"]
)

days = st.slider("Days per week", 1, 7, 4)

minutes = st.slider("Minutes per day", 10, 90, 30)

equipment = st.multiselect(
    "Equipment available",
    ["None", "Dumbbells", "Resistance bands", "Gym access"],
    default=["None"]
)

constraints = st.text_input(
    "Constraints / Injuries (optional)"
)

generate = st.button("Create Plan")

if generate:

    response = llm.invoke(
        prompt_temp.format(
            goal=goal,
            days=days,
            minutes=minutes,
            equipment=", ".join(equipment),
            constraints=constraints if constraints else "None"
        )
    )

    st.write(response.content)
