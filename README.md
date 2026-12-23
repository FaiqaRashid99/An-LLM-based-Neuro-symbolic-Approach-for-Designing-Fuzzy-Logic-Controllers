# LLM-based Neuro-Symbolic Design of Fuzzy Logic Controllers

MS research project: a large language model turns a plain-language control problem into Python controller code, which is then executed, checked and refined.

## How it works

1. A task is described in natural language.
2. A code LLM generates a controller.
3. The code is parsed and executed.
4. The model refines it over several iterations (up to 5).

## Models

- WizardCoder-Python-13B
- DeepSeek-Coder-6.7B
- StarCoder2-7B (configuration included)

The model list in `main()` selects which ones run.

## Example tasks

- Temperature control with a heater and fan
- Water tank level and motor speed control
- Traffic light timing based on vehicle count

## What is measured

Success, iterations needed, execution time, memory use, code quality, and number of fuzzy rules and variables. The notebook also produces comparison charts.

## Running it

Open `Fuzzy-logic-controllers.ipynb` on a GPU runtime, add your own Hugging Face token locally (never commit it), and run the cells in order.
