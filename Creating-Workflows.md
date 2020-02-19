# Overview (current system)
- Two types of classes involved in writing a workflow under the current system
  - Workflow
  - Tasks

## Workflow
- Extends *dataview.models.Workflow*
- Take care of creating the inputs/outputs to the workflow *as a whole*
- Handles specification of which tasks are part of the workflow, how many instances of each task is required, and the edges between them
- *One* per workflow
- Steps:

  1. Create input file(s) that the workflow will acquire the data to be operated on

  2. *(Optional, recommended)* Define String constants for the names of the input file(s) and output file(s) so that IO files can be easily swapped out

  3. *(Optional)* Define any constants that may be relevant to the whole workflow

  4. Implement the constructor, where you initialize the *wins* and *wouts* arrays (arrays of Objects), which are the workflow inputs and outputs respectively

  5. Override the data.models.Workflow.design() method
    * Instantiate tasks using the *addTask()* or *addTasks()* methods
    * Create edges between these tasks using the *addEdge()* or *addEdges_\<pattern\>()* methods
    * Take special ca

## Tasks
- Extends *dataview.models.Task*
- Define a single computational task that makes up the larger workflow
- Handles reading input data from another task (or workflow input), as well as writing its result data to another task (or workflow output)
-Steps:
  1. Implement the constructor, where you initialize the *ins* and *outs* arrays, which correspond to the data the task takes as input and output, respectively
    * Make sure that what is being read in/written out and where it is being read from/written to is well documented so that you are less likely to incorrectly create edges between tasks 
  2. Override the *Task.run()* method, which will actually carry out the computation required of the task
    i. Read inputs from *ins* array
    ii. Implement task functionality
    iii. Write the result to the *outs* array
