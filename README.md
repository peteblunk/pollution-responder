# USCG Incident Response Training Simulation

This is a single-player, scenario-based RPG training simulation designed for U.S. Coast Guard first responders. The application guides the user through a simulated incident, starting with the initial report and pre-departure preparations. The goal is to train responders on critical procedures and decision-making in a controlled, interactive environment.

The first scenario involves a "potential diesel fuel leak from a vessel moored at Pier 3 at a Marina in Smuggler’s Cove on the Kitsap Peninsula."

## Features

*   **Character Creation**: Before starting the simulation, the user creates a character, which includes defining a "preparedness" stat that will influence the outcomes of certain actions.
*   **Interactive Scenarios**: The simulation progresses through a series of phases, starting with an initial incident report and a pre-departure checklist.
*   **Dynamic Events**: Forgetting to check off required items on the pre-departure checklist triggers dynamic events, forcing the user to make decisions and roll dice to mitigate the consequences.
*   **Dice Rolling Mechanics**: The simulation uses a dice-rolling system (d12) to determine the success or failure of certain actions, with the character's "preparedness" stat affecting the outcome.
*   **Event Log**: A detailed event log tracks all user actions, dice rolls, and their outcomes, providing a clear record of the simulation's progress.
*   **Structured Content**: The scenarios, checklists, and events are all defined in a structured and easily extensible format using TypeScript.

## Technology Stack

*   **Framework**: [Next.js](https://nextjs.org/) 15 (with App Router)
*   **Language**: [TypeScript](https://www.typescriptlang.org/)
*   **UI Components**: [shadcn/ui](https://ui.shadcn.com/)
*   **State Management**: React Hooks (`useReducer` and `useContext`)
*   **AI**: [Genkit](https://firebase.google.com/docs/genkit)

## Getting Started

To run the project locally, follow these steps:

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Run the development server**:
    ```bash
    npm run dev
    ```

    The application will be available at [http://localhost:9002](http://localhost:9002).
