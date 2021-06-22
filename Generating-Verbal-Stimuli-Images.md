Follow these instructions to create/update verbal stimuli images.

- clone the repository to your local workstation
- install [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.1)
- review the rest of this page for other instructions/information
- `dotnet run` from within [src/SDCode.VerbalStimuli](/evmadden/SDCexp1/tree/master/src/SDCode.VerbalStimuli)

## Sentences

Verbal stimuli images are generated from authoritative sentences which are managed in a CSV file included in the repository:

[src/SDCode.VerbalStimuli/VerbalStimuli.csv](/evmadden/SDCexp1/tree/master/src/SDCode.VerbalStimuli/VerbalStimuli.csv)

This CSV file has 6 columns:

| Column  | Description |
| ------------- | ------------- |
| Index | The filename (sans extension) of the image to be created. |
| Fragment1 | The sentence fragment before the styled fragment. |
| Fragment2 | The sentence fragment to be styled. |
| Fragment3 | The sentence fragment after the styled fragment. |
| Fragment2AdjustmentX | The horizontal adjustment, in pixels, to apply when rendering Fragment2. |
| Fragment3AdjustmentX | The horizontal adjustment, in pixels, to apply when rendering Fragment3. |

Edit this file accordingly before executing the VerbalStimuli software.

## Output

The images are generated in the following folder:

[src/assets/img/Stimuli/Verbal](/evmadden/SDCexp1/tree/master/src/assets/img/Stimuli/Verbal)

The generated images themselves are committed to the repository because subtle text-rendering differences occur when creating the images on workstations of differing operating systems, and the appearance of these images, as eventually seen by test participants, must be carefully controlled.