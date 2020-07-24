# GoldHunterEncounter Documentation

## Getting Started

To utilize the GoldHunterEncounter functions, call them from a GoldHunterEncounter object.

    encounterEngine = GoldHunterEncounter()

## Functions

### getEncounterResults( agents,  goldResource = None)

This function chooses the encounter that will happen based on what strategies the agents will take and simulates it.

Call this function to simulate an encounter between agents.

**Returns -** Dictionary with the original agents as the keys and a copy of the agents with changes as the value.
Changes to the gold resource, if any, will be included to this dictionary.

#### Parameters:

* **agents -** List of agents that will be participating in the encounter.

* **goldResource -** Gold resource object to use as part of the encounter. None by default.


### predictEncounterPayoff(agent, nextAction, gridWorld)

This function calculates and returns the amount of gold an agent will have if they take a certain action.

Call this function for agents trying to find their most favorable action.

**Returns -** Integer representing the agent's future gold value if they take the action.

#### Parameters:

* **agent -** The agent in question.

* **nextAction -** The action the agent wants to take.

* **gridWorld -** The gridWorld that the agent is acting in.


### predictPossibleEncounter(agent, nextAction, gridWorld)

This function determines whether an agent's next action could result in an encounter.

Call this function if the agent is avoiding or seeking encounters.

**Returns -** Boolean representing whether an encounter could happen or not.

#### Parameters:

* **agent -** The agent taking the action.

* **nextAction -** The action the agent is attempting to take.

* **gridWorld -** The gridWorld that the agent is acting in.


### getPayoffFromEncounterResults(agent, encounterResults)

This function extracts the changes an agent receives from the encounter results dictionary.

Call this function to neatly get any changes made to the agent from an encounter.

**Returns -** A copy of the agent with changes from the encounter

#### Parameters:

* **agent -** The agent whose changes are being collected

* **encounterResults -** Dictionary with the original agents as the keys and a copy of the agents with changes as the value. Should be created from the getEncounterResults() function.
