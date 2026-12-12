
## Overview

The fundamental Testing techniques applied during the development of a Software product can be categorized as shown.

```mermaid
flowchart LR
    subgraph BB ["Tecniche black-box"]
        direction TB
        BB1["Partizionamento di equivalenza"]
        BB2["Analisi dei valori limite"]
        BB3["Testing della tabella delle decisioni"]
        BB4["Testing delle transizioni di stato"]
    end

    subgraph WB ["Tecniche white-box"]
        direction TB
        WB1["Testing delle istruzioni"]
        WB2["Testing dei rami"]
    end

    subgraph EB ["Tecniche basate sull'esperienza"]
        direction TB
        EB1["Error Guessing"]
        EB2["Testing esplorativo"]
        EB3["Testing Checklist-Based"]
    end

    style BB fill:none,stroke:#0284c7,stroke-width:2px,color:#0f172a
    style WB fill:none,stroke:#059669,stroke-width:2px,color:#0f172a
    style EB fill:none,stroke:#7e22ce,stroke-width:2px,color:#0f172a

    style BB1 fill:none,stroke:#0284c7,color:#0f172a
    style BB2 fill:none,stroke:#0284c7,color:#0f172a
    style BB3 fill:none,stroke:#0284c7,color:#0f172a
    style BB4 fill:none,stroke:#0284c7,color:#0f172a

    style WB1 fill:none,stroke:#059669,color:#0f172a
    style WB2 fill:none,stroke:#059669,color:#0f172a

    style EB1 fill:none,stroke:#7e22ce,color:#0f172a
    style EB2 fill:none,stroke:#7e22ce,color:#0f172a
    style EB3 fill:none,stroke:#7e22ce,color:#0f172a
```

- **Black-box Test techniques**: functional and non-functional analysis of the Test object without referring to or knowing its internal instruction.
	- <u>Equivalence partitioning</u>: division of inputs/outputs into classes (equivalence classes) that behave the same way. Verifies one value per class.
	- <u>Boundary value analysis</u>: Testing of the boundary values of classes, where defects usually concentrate.
	- <u>Decision table testing</u>: representation of combinations of conditions and actions. Each rule becomes a Test case for complex logic.
	- <u>State transition testing</u>: modeling of states/events/transitions. Covers states, valid and invalid transitions, sequences and loops.
- **White-box Test techniques**: analysis of the internal structure of the Test object by directly accessing the source code.
	- <u>Statement testing</u>: verification of every code statement.
	- <u>Branch testing</u>: verification of every code flow.
- **Experience-based Test techniques**: analysis of the Test object without knowing its internal structure, as with black-box techniques, but using heuristic approaches and relying on the Software Tester's experience and knowledge.
	- <u>Error Guessing</u>: hypothesizing typical defects and creating targeted Tests.
	- <u>Exploratory testing</u>: exploration, design and execution together, adapting to results.
	- <u>Checklist-Based testing</u>: use of checklists from standards/experience for consistency and coverage of known aspects.

---

## Black-box techniques

### Equivalence partitioning

**Equivalence classes**
An equivalence class is a subset of inputs and outputs, but more generally also internal values, parameters, etc., for which the Test object is expected to behave the same way.

**Characteristics of equivalence classes**
Equivalence classes cannot overlap: if an input belongs to an equivalence class, it cannot belong to another class.
An equivalence class cannot be empty; it must contain at least one element.
In general, equivalence classes can be finite or infinite sets of elements, ordered or unordered, continuous or discrete.

**Principle of equivalence classes**
All input elements belonging to the same equivalence class are processed the same way, producing coherent outputs.
For this reason, if a Test on some value of the equivalence class detects a defect, the same defect will be detected by any other value of the same class.
For each equivalence class, it is sufficient to Test a single representative element.

**Valid and invalid equivalence classes**
An equivalence class is called valid if it contains only valid elements.
An equivalence class is called invalid if it contains only invalid elements.
An equivalence class cannot have both valid and invalid elements: it contains either only valid or only invalid elements.

**Partitioning into equivalence classes and coverage**
The partitioning activity consists of identifying the equivalence classes of inputs/outputs for the object under Test.
100% coverage of all equivalence classes is guaranteed if at least one element is Tested for each class, considering both valid and invalid classes.

**Each Choice**
With multiple sets of partitions, for example when the Test object accepts more than one input value, the minimum coverage criterion is Each Choice: every partition of every set exercised at least once guarantees 100% coverage without considering all combinations.

#### Examples of equivalence classes

Below are some examples of equivalence classes.

**1 - Single input with a natural numeric range**
The object under Test accepts age values between 18 and 65 years inclusive. It rejects all other ages.

- Valid class: {18, 19, 20, ... , 63, 64, 65}
- Invalid class (below 18): {..., 15, 16, 17}
- Invalid class (above 65): {66, 67, 68, ...}

On a single line: {..., 15, 16, 17} {18, 19, 20, ... , 63, 64, 65} {66, 67, 68, ...}
This is an example of an ordered partition of valid and invalid classes.

**2 - Discrete unordered partition**
The object under Test accepts only 3 colors: red, green, blue. It discards all others.

- Valid class 1: {red}
- Valid class 2: {green}
- Valid class 3: {blue}
- Invalid class: {all other colors}

The invalid class is an example of an unordered partition because there is no intrinsic order to the class.

**3 - Input with type and format constraints**
The object under Test accepts tax codes of 16 alphanumeric characters.

- Valid class: the set of all alphanumeric strings of length 16.
- Invalid class (on length): the set of all alphanumeric strings of length different from 16.
- Invalid class (on character type): the set of all strings containing at least one special character (e.g. N/A, =, ?...) of length 16.

Note that strings containing special characters and having a length different from 16 belong to both invalid equivalence classes.

**4 - Boolean input**
The object under Test accepts only True or False

- Valid class (true): {True}
- Valid class (false): {False}
- Invalid class: anything else.

The set {True, False} is not an equivalence class. This is because the object's behavior changes based on the input provided.

**5 - Multiple inputs and Each Choice**
The Test object accepts 2 inputs simultaneously:
- Travel input: {Economy, Business}, valid partitions
- Baggage input (boolean): {True, False}, valid partitions

Equivalence classes for the travel input:
- V1: {Economy}
- V2: {Business}
- I1: {Other}, invalid

Equivalence classes for the baggage input:
- V3: {True}
- V4: {False}
- I2: {Non-boolean}, invalid

Visually, the inputs can be organized in a matrix:

<table>
  <thead>
    <tr>
      <th>Input matrix</th>
      <th>True</th>
      <th>False</th>
      <th>Non-boolean</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Economy</strong></td>
      <td style="background-color: rgba(46, 204, 113, 0.28);"><strong>Valid input</strong><br>{Economy, True}</td>
      <td style="background-color: rgba(52, 152, 219, 0.28);"><strong>Valid input</strong><br>{Economy, False}</td>
      <td style="background-color: rgba(241, 196, 15, 0.28);"><strong>Invalid input</strong><br>{Economy, Non-boolean}</td>
    </tr>
    <tr>
      <td><strong>Business</strong></td>
      <td style="background-color: rgba(52, 152, 219, 0.28);"><strong>Valid input</strong><br>{Business, True}</td>
      <td style="background-color: rgba(46, 204, 113, 0.28);"><strong>Valid input</strong><br>{Business, False}</td>
      <td style="background-color: rgba(241, 196, 15, 0.28);"><strong>Invalid input</strong><br>{Business, Non-boolean}</td>
    </tr>
    <tr>
      <td><strong>Other</strong></td>
      <td style="background-color: rgba(230, 126, 34, 0.30);"><strong>Invalid input</strong><br>{Other, True}</td>
      <td style="background-color: rgba(230, 126, 34, 0.30);"><strong>Invalid input</strong><br>{Other, False}</td>
      <td style="background-color: rgba(231, 76, 60, 0.28);"><strong>Double invalid</strong><br>{Other, Non-boolean}</td>
    </tr>
  </tbody>
</table>

> Note: the cells of the matrix are combinations of the 2 inputs, not equivalence classes.

*Each Choice* requires that every partition of every set be exercised at least once. With 2 sets of 2 valid partitions, 2 Test cases are enough: either Test the diagonal (green cells) or the anti-diagonal (blue cells).
Invalid partitions are Tested one at a time with the other parameter set to a valid value: it is sufficient to Test one of the 2 yellow cells and one of the 2 orange cells to cover the invalid equivalence classes at least once.

### Boundary value analysis

**Boundary values**
For an ordered equivalence class, its extremes are called boundary values.
For unordered equivalence classes, it is not possible to define boundary values.

**Boundary value analysis**
Boundary value analysis is the technique that exercises the boundaries of equivalence partitions in Tests rather than internal values, since developers are more likely to make mistakes precisely at class boundaries.
The typical defects detected are indeed misplaced or missing boundaries.

Below is a purely qualitative bar chart of the probability of finding a bug when exercising an ordered equivalence class. The example shown is the valid equivalence class x = {18, 19, 20, ..., 63, 64, 65}, where the lower and upper boundary values are 18 and 65 respectively.

```mermaid
---
config:
    themeVariables:
        xyChart:
            plotColorPalette: "#E63946"
---
xychart-beta
    title "Boundary Value Analysis - Probability of Bug"
    x-axis "Input values (Valid partition: 18 - 65)" [13, 14, 15, 16, 17, 18, 19, 20, 23, 28, 35, 41.5, 48, 55, 60, 63, 64, 65, 66, 67, 68, 69, 70]
    y-axis "Qualitative probability of bug" 0 --> 100
    bar [1, 2, 10, 60, 90, 90, 60, 10, 2, 1, 1, 1, 1, 1, 2, 10, 60, 90, 90, 60, 10, 2, 1]
```

Defects tend to be found more frequently at the extreme values of the reference partition and at the immediately adjacent values.

**Boundary value analysis techniques:**
ISTQB (Foundation Level) promotes 2 techniques for boundary value coverage:

- <u>2-value analysis</u>: for each boundary value, the boundary value and its nearest adjacent value in the adjacent partition are Tested.
- <u>3-value analysis</u>: for each boundary value, the boundary value and both adjacent values are Tested. One value belongs to the adjacent partition.

#### Example of boundary value analysis

**1 - Single input with a natural numeric range**
The object under Test accepts age values between 18 and 65 years inclusive. It rejects all other ages by sending a rejection message to the user.

Constraints:
- Age must be a natural number
- Minimum age: 0
- Maximum age: 99

The system behaves differently if inputs that do not satisfy the constraints are provided (error message on screen for the user).

- Valid class: {18, 19, 20, ... , 63, 64, 65}
- Invalid class (below 18): {0, 1, 2, ..., 15, 16, 17}
- Invalid class (above 65): {66, 67, 68, 97, 98, 99}
- Invalid class (below 0): {..., -3, -2, -1}
- Invalid class (above 99): {100, 101, 102, ...}
- Invalid class (character as input): {set of characters}
- Invalid class (decimal number as input): {set of rational numbers}

On a single line: {..., -3, -2, -1} {0, 1, 2, ..., 15, 16, 17} {18, 19, 20, ... , 63, 64, 65} {66, 67, 68, ..., 97, 98, 99} {100, 101, 102, ...}

The boundary values are identified below:

Boundary values: {-1, 0, 17, 18, 65, 66, 99, 100}

**2-value analysis**

For each boundary value, the boundary value and the nearest value belonging to the adjacent class are Tested.

TC1:
- Input: {-1}
- Expected output: error message
TC2:
- Input: {0}
- Expected output: age rejection message
TC3:
- Input: {17}
- Expected output: age rejection message
TC4:
- Input: {18}
- Expected output: age accepted
TC5:
- Input: {65}
- Expected output: age accepted
TC6:
- Input: {66}
- Expected output: age rejection message
TC7:
- Input: {99}
- Expected output: age rejection message
TC8:
- Input: {100}
- Expected output: error message
TC9 (robustness):
- Input: {a}
- Output: error message
TC10 (robustness):
- Input: {1.2}
- Output: error message

**3-value analysis**

For each boundary value, the boundary value and the 2 adjacent values are Tested, one of which belongs to the adjacent equivalence class.

TC1:
- Input: {-2}
- Expected output: error message
TC2:
- Input: {-1}
- Expected output: error message
TC3:
- Input {0}
- Expected output: age rejection message
TC4:
- Input {1}
- Expected output: age rejection message
TC5:
- Input: {16}
- Expected output: age rejection message
TC6:
- Input: {17}
- Expected output: age rejection message
TC7:
- Input {18}
- Expected output: age accepted
TC8:
- Input {19}
- Expected output: age accepted
TC9:
- Input: {64}
- Expected output: age accepted
TC10:
- Input: {65}
- Expected output: age accepted
TC11:
- Input {66}
- Expected output: age rejection message
TC12:
- Input {67}
- Expected output: age rejection message
TC13:
- Input: {98}
- Expected output: age rejection message
TC14:
- Input: {99}
- Expected output: age rejection message
TC15:
- Input {100}
- Expected output: error message
TC16:
- Input {101}
- Expected output: error message
TC17 (robustness):
- Input: {a}
- Output: error message
TC18 (robustness):
- Input: {1.2}
- Output: error message

**3-value analysis is more effective**
3-value analysis is more rigorous than 2-value analysis because it detects defects that 2-value analysis overlooks.
Returning to the previous exercise, if the implementation accepted only the boundary values, for example `IF (age = 18 OR age = 65)` instead of `IF (age ≥ 18 AND age ≤ 65)`, 2-value analysis would pass without detecting anything since `18` and `65` are accepted, `17` and `66` rejected.
3-value analysis, by Testing `19` and `64`, would discover that they are rejected although they should be accepted, and the defect would emerge.

### Decision table testing

**Decision table**
A decision table is a tool for Testing requirements that specify how different combinations of conditions produce different results.
A decision table allows complex Business rules to be represented systematically.

**Decision table layout**
A decision table is composed as follows:

- <u>Rows</u>: rows contain the conditions (inputs) and the resulting actions (outputs).
- <u>Columns</u>: columns contain the decision rules, unique combinations of conditions with the associated actions.

**Forms of decision tables**
A decision table can be of two different types:

- <u>Limited-entry</u>: conditions and actions are purely boolean.
- <u>Extended-entry</u>: conditions and actions can take multiple values, not necessarily only boolean.

**Notation**
In decision tables the following symbology is often adopted:

- **T** $\to$ Condition true.
- **F** $\to$ Condition false.
- **-** $\to$ Irrelevant condition/action.
- **N/A** $\to$ Condition/action not feasible for that rule.
- **X** $\to$ Action to execute
An empty cell indicates an action not to execute.

**Creating a decision table**
To create a decision table, one can proceed as described:

1. Identify conditions and actions from the requirements/business rules. They become the rows of the table.
2. List the possible combinations of conditions. Each feasible combination becomes a column of the table.
3. Fill in the values and mark the actions.
4. Simplify the table by eliminating columns with non-feasible combinations.
5. Minimize by merging into a single column the columns in which some conditions do not affect the result.

**Coverage of a decision table**
The coverage elements are the columns containing feasible combinations of conditions (the decision rules).
Coverage is measured as the ratio between the columns exercised and the total number of feasible columns.
Non-feasible columns are eliminated and do not count, while minimized columns represent multiple combinations with a single column.
For 100% coverage, every Test case must exercise all feasible columns, hence every rule at least once.

#### Examples of a decision table

**1 - Limited-Entry table**
Below is an example of a limited-entry decision table describing the approval or rejection of a money loan based on the subject's age and income.

Business rules:
- The loan is approved if the applicant's age is greater than or equal to 18 and they have an income greater than or equal to 1000.
- The loan is rejected in all other cases.

Below is the decision table for this scenario.

| Conditions / Actions | R1  | R2  | R3  | R4  |
| -------------------- | :-: | :-: | :-: | :-: |
| Age ≥ 18             |  T  |  T  |  F  |  F  |
| Income ≥ 1000        |  T  |  F  |  T  |  F  |
| **Approve loan**     |  X  |     |     |     |
| **Reject**           |     |  X  |  X  |  X  |

Columns R1, R2, R3 and R4 represent the 4 possible cases.

#### Example of decision table testing

The scenario is that of an online order shipment.
The Business logic is described below.

**Requirements (business rules):**
- Free shipping if the order is greater than or equal to 50 € and the customer is enrolled in the loyalty program.
- Free shipping also if the order is greater than or equal to 100 €, regardless of enrollment.
- Otherwise shipping is paid, at a cost of 5 €.
- If the address is out of zone, a surcharge of 10 € is always applied in addition to the above.

**Identified conditions:**
- C1: Order greater than or equal to 50 € - Boolean
- C2: Customer enrolled in the loyalty program - Boolean
- C3: Order greater than or equal to 100 € - Boolean
- C4: Address out of zone - Boolean

**Actions:**
- A1: Free shipping
- A2: Shipping 5 €
- A3: Surcharge 10 €

The decision table (raw, without simplifications) is represented below:

| Conditions / Actions                      | R1  | R2  | R3  | R4  | R5  | R6  | R7  | R8  | R9  | R10 | R11 | R12 | R13 | R14 | R15 | R16 |
| ----------------------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **C1: Order greater than or equal to 50 €** |  F  |  F  |  F  |  F  |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |  T  |  T  |  T  |  T  |
| **C2: Customer enrolled**                 |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |
| **C3: Order greater than or equal to 100 €** |  F  |  F  |  T  |  T  |  F  |  F  |  T  |  T  |  F  |  F  |  T  |  T  |  F  |  F  |  T  |  T  |
| **C4: Out of zone**                       |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |
| **A1: Free shipping**                     |     |     | N/A | N/A |     |     | N/A | N/A |     |     |  X  |  X  |  X  |  X  |  X  |  X  |
| **A2: Shipping 5 €**                      |  X  |  X  | N/A | N/A |  X  |  X  | N/A | N/A |  X  |  X  |     |     |     |     |     |     |
| **A3: Surcharge 10 €**                    |     |  X  | N/A | N/A |     |  X  | N/A | N/A |     |  X  |     |  X  |     |  X  |     |  X  |

Some combinations are impossible, as highlighted by N/A.
Indeed, conditions R3, R4, R7 and R8 show that the order placed is greater than or equal to 100 € (T), so it is not possible to have the "order greater than or equal to 50 €" cell set to False (F).

Eliminating the impossible conditions, we get a simpler table:

| Conditions / Actions                      | R1  | R2  | R3  | R4  | R5  | R6  | R7  | R8  | R9  | R10 | R11 | R12 |
| ----------------------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **C1: Order greater than or equal to 50 €** |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |  T  |  T  |  T  |  T  |
| **C2: Customer enrolled**                 |  F  |  F  |  T  |  T  |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |
| **C3: Order greater than or equal to 100 €** |  F  |  F  |  F  |  F  |  F  |  F  |  T  |  T  |  F  |  F  |  T  |  T  |
| **C4: Out of zone**                       |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |
| **A1: Free shipping**                     |     |     |     |     |     |     |  X  |  X  |  X  |  X  |  X  |  X  |
| **A2: Shipping 5 €**                      |  X  |  X  |  X  |  X  |  X  |  X  |     |     |     |     |     |     |
| **A3: Surcharge 10 €**                    |     |  X  |     |  X  |     |  X  |     |  X  |     |  X  |     |  X  |

The columns went down from 16 to 12.

We can now apply simplifications to the table to reduce its complexity, applying only the Business rules.
Letting an LLM (in *Reasoning mode*) perform the simplification, a table with 8 columns is obtained.

Below is a possible solution:

| Conditions / Actions                      | **R1** | **R2** | **R3** | **R4** | **R5** | **R6** | **R7** | **R8** |
| ----------------------------------------- | :----: | :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| **C1: Order greater than or equal to 50 €** |   T    |   T    |   F    |   T    |   T    |   T    |   F    |   T    |
| **C2: Customer enrolled**                 | **–**  |   T    | **–**  |   F    | **–**  |   T    | **–**  |   F    |
| **C3: Order greater than or equal to 100 €** |   T    |   F    |   F    |   F    |   T    |   F    |   F    |   F    |
| **C4: Out of zone**                       |   F    |   F    |   F    |   F    |   T    |   T    |   T    |   T    |
| **A1: Free shipping**                     |   X    |   X    |        |        |   X    |   X    |        |        |
| **A2: Shipping 5 €**                      |        |        |   X    |   X    |        |        |   X    |   X    |
| **A3: Surcharge 10 €**                    |        |        |        |        |   X    |   X    |   X    |   X    |

To achieve 100% coverage of the decision table, only 8 Tests are needed, one for each column.

An example Test Suite is the following:

TC1:
- Order = 100 €
- Customer enrolled: True
- Customer out of zone: False
- Expected output: shipping is free
TC2:
- Order = 50 €
- Customer enrolled: True
- Customer out of zone: False
- Expected output: shipping is free
TC3:
- Order = 49 €
- Customer enrolled: False
- Customer out of zone: False
- Expected output: shipping costs 5 €
TC4:
- Order = 50 €
- Customer enrolled: False
- Customer out of zone: False
- Expected output: shipping costs 5 €
TC5:
- Order = 100 €
- Customer enrolled: False
- Customer out of zone: True
- Expected output: shipping is free, but a 10 € surcharge is applied to the product
TC6:
- Order = 50 €
- Customer enrolled: True
- Customer out of zone: True
- Expected output: shipping is free, but a 10 € surcharge is applied to the product
TC7:
- Order = 49 €
- Customer enrolled: False
- Customer out of zone: True
- Expected output: shipping costs 5 € and a 10 € surcharge is applied to the product
TC8:
- Order = 50 €
- Customer enrolled: False
- Customer out of zone: True
- Expected output: shipping costs 5 € and a 10 € surcharge is applied to the product

Below is the traceability between Test Cases and conditions:

| Conditions / Actions / Test Case          | **R1**  | **R2**  | **R3**  | **R4**  | **R5**  | **R6**  | **R7**  | **R8**  |
| :---------------------------------------- | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: |
| **C1: Order greater than or equal to 50 €** |    T    |    T    |    F    |    T    |    T    |    T    |    F    |    T    |
| **C2: Customer enrolled**                 |  **–**  |    T    |  **–**  |    F    |  **–**  |    T    |  **–**  |    F    |
| **C3: Order greater than or equal to 100 €** |    T    |    F    |    F    |    F    |    T    |    F    |    F    |    F    |
| **C4: Out of zone**                       |    F    |    F    |    F    |    F    |    T    |    T    |    T    |    T    |
| **A1: Free shipping**                     |    X    |    X    |         |         |    X    |    X    |         |         |
| **A2: Shipping 5 €**                      |         |         |    X    |    X    |         |         |    X    |    X    |
| **A3: Surcharge 10 €**                    |         |         |         |         |    X    |    X    |    X    |    X    |
| **Test Case**                             | **TC1** | **TC2** | **TC3** | **TC4** | **TC5** | **TC6** | **TC7** | **TC8** |

**2 - Extended-Entry table**
Below is an exercise on an Extended-Entry table. The scenario is the following: a help desk system that assigns tickets and defines the *Service Level Agreement (SLA)*: the maximum time within which the ticket must be taken charge of/resolved.

Logic rules:
- If the technician is not available, then the ticket remains suspended with SLA "None"
- If the technician is available:
	- If the customer is "Standard":
		- If the ticket priority is "Low", ticket management is "Automatic" and the SLA level is "48h".
		- If the ticket priority is "Medium", ticket management is "Manual" and the SLA level is "24h".
		- If the ticket priority is "High", ticket management is "Escalation" and the SLA level is "4h".
	- If the customer is "Premium":
		- If the ticket priority is "Low", ticket management is "Automatic" and the SLA level is "24h".
			- If the ticket priority is "Medium", ticket management is "Manual" and the SLA level is "4h".
			- If the ticket priority is "High", ticket management is "Escalation" and the SLA level is "4h".

The conditions and actions are identified below:

**Conditions**
- C1 - Priority: Low, Medium, High.
- C2 - Customer type: Standard, Premium.
- C3 - Technician available: Yes, No.

**Actions**
- A1 - Ticket management: Automatic, Manual, Escalation, Suspended.
- A2 - SLA: 48h, 24h, 4h, None.

Below is the decision table (raw):

| Conditions / Actions     | R1         | R2       | R3         | R4       | R5       | R6       | R7         | R8      | R9         | R10     | R11     | R12     |
| ------------------------ | ---------- | -------- | ---------- | -------- | -------- | -------- | ---------- | ------- | ---------- | ------- | ------- | ------- |
| C1 - Priority            | Low        | Medium   | High       | Low      | Medium   | High     | Low        | Medium  | High       | Low     | Medium  | High    |
| C2 - Customer type       | Standard   | Standard | Standard   | Standard | Standard | Standard | Premium    | Premium | Premium    | Premium | Premium | Premium |
| C3 - Technician available| T          | T        | T          | F        | F        | F        | T          | T       | T          | F       | F       | F       |
| A1 - Ticket management   | Automatic  | Manual   | Escalation | Suspended| Suspended| Suspended| Automatic  | Manual  | Escalation | Suspended| Suspended| Suspended|
| A2 - SLA                 | 48h        | 24h      | 4h         | None     | None     | None     | 24h        | 4h      | 4h         | None    | None    | None    |

Note that if the technician is not available, the ticket is suspended and the SLA is not applied for any customer type or priority. The table can be simplified as shown:

| Conditions / Actions     | R1         | R2       | R3         | R4         | R5      | R6         | R7      |
| ------------------------ | ---------- | -------- | ---------- | ---------- | ------- | ---------- | ------- |
| C1 - Priority            | Low        | Medium   | High       | Low        | Medium  | High       | -       |
| C2 - Customer type       | Standard   | Standard | Standard   | Premium    | Premium | Premium    | -       |
| C3 - Technician available| T          | T        | T          | T          | T       | T          | F       |
| A1 - Ticket management   | Automatic  | Manual   | Escalation | Automatic  | Manual  | Escalation | Suspended|
| A2 - SLA                 | 48h        | 24h      | 4h         | 24h        | 4h      | 4h         | None    |

Let us compare scenarios R3 and R6, which produce the exact same actions:

| Conditions / Actions     | R3              | R6             |
| ------------------------ | --------------- | -------------- |
| C1 - Priority            | High            | High           |
| C2 - Customer type       | <u>Standard</u> | <u>Premium</u> |
| C3 - Technician available| T               | T              |
| A1 - Ticket management   | Escalation      | Escalation     |
| A2 - SLA                 | 4h              | 4h             |

R3 and R6 differ only in the customer type. The table can be further minimized as shown:

| Conditions / Actions     | R1         | R2       | R3         | R4         | R5      | R6      |
| ------------------------ | ---------- | -------- | ---------- | ---------- | ------- | ------- |
| C1 - Priority            | Low        | Medium   | High       | Low        | Medium  | -       |
| C2 - Customer type       | Standard   | Standard | -          | Premium    | Premium | -       |
| C3 - Technician available| T          | T        | T          | T          | T       | F       |
| A1 - Ticket management   | Automatic  | Manual   | Escalation | Automatic  | Manual  | Suspended|
| A2 - SLA                 | 48h        | 24h      | 4h         | 24h        | 4h      | None    |

To achieve 100% coverage, all columns must be exercised at least once. Below is a possible Test Suite:

TC1:
- Priority: Low.
- Customer type: Standard.
- Technician available: Yes.
- Expected output: Automatic ticket management and SLA 48h.
TC2:
- Priority: Medium.
- Customer type: Standard.
- Technician available: Yes.
- Expected output: Manual ticket management and SLA 24h.
TC3:
- Priority: High.
- Customer type: Premium.
- Technician available: Yes.
- Expected output: Escalation ticket management and SLA 4h.
TC4:
- Priority: Low.
- Customer type: Premium.
- Technician available: Yes.
- Expected output: Automatic ticket management and SLA 24h.
TC5:
- Priority: Medium.
- Customer type: Premium.
- Technician available: Yes.
- Expected output: Manual ticket management and SLA 4h.
TC6:
- Priority: Medium.
- Customer type: Premium.
- Technician available: No.
- Expected output: Ticket suspended and no SLA applied.

Finally, the Test-Case vs decision table mapping:

| Conditions / Actions     | R1         | R2       | R3         | R4         | R5      | R6      |
| ------------------------ | ---------- | -------- | ---------- | ---------- | ------- | ------- |
| C1 - Priority            | Low        | Medium   | High       | Low        | Medium  | -       |
| C2 - Customer type       | Standard   | Standard | -          | Premium    | Premium | -       |
| C3 - Technician available| T          | T        | T          | T          | T       | F       |
| A1 - Ticket management   | Automatic  | Manual   | Escalation | Automatic  | Manual  | Suspended|
| A2 - SLA                 | 48h        | 24h      | 4h         | 24h        | 4h      | None    |
| Test Case                | TC1        | TC2      | TC3        | TC4        | TC5     | TC6     |

### State transition testing

**Software state**
A state is a stable condition or situation in which a Software system finds itself at a given moment, determined by the values of its variables, memory, allocated resources and the execution context.
The state represents the system's position in its life cycle and influences how it will react to subsequent events.

**State transition**
A state transition is the passage from a starting state to a destination state triggered by an event, which may be qualified by a *guard condition* and may produce an action.

The common syntax is:
	*event (guard condition) / action*

**Valid and invalid transitions**
A valid transition is a passage allowed by the system specification, while an invalid transition is a passage not allowed by the specification, i.e. an event that should not cause any state change in that state.
Testing invalid transitions verifies that the system correctly rejects disallowed events (robustness Testing).

**Transition diagram**
A transition diagram (*State Diagram*) is a graphical model that describes the behavior of a system by showing its possible states (represented as nodes/ovals) and the valid transitions between states (represented as oriented arrows).
A transition is initiated by an event, possibly qualified by a guard condition; transitions are assumed to be instantaneous and may sometimes cause an action in the Software; guard conditions and actions may be omitted if they do not exist or are irrelevant to the Tester;
the diagram shows only valid transitions while invalid transitions are not explicitly represented.

**Transition table**
A transition table (*State Table*) is a model equivalent to the transition diagram, but in tabular form.
It is particularly useful because, unlike the diagram, it explicitly shows invalid transitions as well.

A typical decision table has this structure:
- Rows represent the system states. Each row is a state.
- Columns represent the events (together with guard conditions, if they exist). Each column is an event.
- Cells are the transitions that contain the destination state and the resulting actions (if defined). Each cell is a transition containing the resulting state and action. Empty cells are invalid transitions, the events not allowed in that state.

**Creating a transition table**
To create a transition table, the following steps can be performed:
1. Identify the system states and arrange them as rows.
2. Identify the relevant events with any guard conditions and arrange them as columns.
3. Fill in each cell by crossing the starting state and the event:
    - If the event is allowed in that state, insert the destination state and action (if expected).
    - If the event is not allowed, leave the cell empty (invalid transition).
4. Verify consistency with the state diagram (if available). Every arrow in the diagram must correspond to a non-empty cell, and vice versa.

**Coverage elements in state transition testing**
The main coverage elements in state transition testing are 3:
- <u>All states coverage</u>: the coverage element is the state. Coverage is measured as the ratio between the states exercised and the total number of states.
- <u>Valid transitions coverage</u>: the coverage element is the valid transition. Coverage is measured as the ratio between the valid transitions exercised and the total number of possible valid transitions.
- <u>All transitions coverage</u>: the coverage element is the transition, valid or invalid. Coverage is measured as the ratio between the valid and invalid transitions exercised and the total number of state transitions.

All states coverage is weaker than valid transitions coverage because it does not imply valid transitions coverage, while the converse is true: complete valid transitions coverage guarantees complete all states coverage.
Complete all transitions coverage, valid and invalid, guarantees both of the previous ones and is recommended as a minimum requirement for Mission-Critical and Safety-Critical Software.

#### Examples of state transition testing

**1 - Transitions of an automatic gate (no guard conditions)**
The Software of an automatic gate can be in 3 states: "Closed", "Open" or "Blocked". The trigger events are: "open", "close", "obstruct", "unlock".

The actions associated with each event are listed below:
- open: motorForward.
- close: motorBackward.
- obstruct: reversal.
- unlock: reset.

The valid transitions are listed below (actions are indicated after `/`):
- Closed --open / motorForward $\to$ Open.
- Open --close / motorBackward $\to$ Closed.
- Open --obstruct / reversal $\to$ Blocked.
- Blocked --unlock / reset $\to$ Closed.

**State transition diagram**
The state transition diagram of the automatic gate is shown below:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: open / motorForward
    Open --> Closed: close / motorBackward
    Open --> Blocked: obstruct / reversal
    Blocked --> Closed: unlock / reset
```

The diagram shows only valid transitions. Invalid transitions do not appear.

**State transition table**
The state transition table of the gate is shown below:

| State \ Event | open                  | close                  | obstruct             | unlock        |
| ------------- | --------------------- | ---------------------- | -------------------- | ------------- |
| **Closed**    | Open / motorForward   |                        |                      |               |
| **Open**      |                       | Closed / motorBackward | Blocked / reversal   |               |
| **Blocked**   |                       |                        |                      | Closed / reset |

Rows are states, columns are events. Each cell contains destination state / action.
Empty cells represent invalid transitions (an advantage over the state diagram for Testing).

**Transition table testing**
Below are 3 Test Suites for each coverage criterion of the transition table:

**1 - States coverage**
The states coverage criterion requires exercising all states at least once. For this, a single Test case that executes a complete cycle is sufficient.

TC1:
	1. From state "Closed", execute trigger "open".
		- Expected action: "motorForward".
		- Expected destination state: "Open".
	2. From state "Open", execute trigger "obstruct".
		- Expected action: "reversal".
		- Expected destination state: "Blocked".
	3. From state "Blocked", execute trigger "unlock".
		- Expected action: "reset".
		- Expected destination state: "Closed".

**2 - Valid transitions coverage**
The valid transitions coverage criterion requires exercising all valid transitions at least once. For this, 2 Test Cases are needed.

TC1:
	1. From state "Closed", execute trigger "open".
		- Expected action: "motorForward".
		- Expected destination state: "Open".
	2. From state "Open", execute trigger "close".
		- Expected action: "motorBackward".
		- Expected destination state: "Closed".

TC2:
	1. From state "Closed", execute "open".
	    - Expected action: "motorForward".
	    - Expected destination state: "Open".
	2. From state "Open", execute "obstruct".
	    - Expected action: "reversal".
	    - Expected destination state: "Blocked".
	3. From state "Blocked", execute "unlock".
	    - Expected action: "reset".
	    - Expected destination state: "Closed".

**3 - All transitions coverage**
The all transitions coverage criterion requires exercising all valid transitions at least once and forcing invalid ones. For this, 10 Test Cases are needed: 2 for valid transitions and 8 for invalid ones.

**Valid transitions**
TC1:
	1. From state "Closed", execute trigger "open".
		- Expected action: "motorForward".
		- Expected destination state: "Open".
	2. From state "Open", execute trigger "close".
		- Expected action: "motorBackward".
		- Expected destination state: "Closed".

TC2:
	1. From state "Closed", execute "open".
	    - Expected action: "motorForward".
	    - Expected destination state: "Open".
	2. From state "Open", execute "obstruct".
	    - Expected action: "reversal".
	    - Expected destination state: "Blocked".
	3. From state "Blocked", execute "unlock".
	    - Expected action: "reset".
	    - Expected destination state: "Closed".

**Invalid transitions**
TC3:
1. From state "Closed", execute trigger "open".
    - Expected action: "motorForward".
    - Expected destination state: "Open".
2. From state "Open", execute trigger "open".
    - Expected action: none.
    - Expected destination state: "Open".

TC4:
1. From state "Closed", execute trigger "open".
    - Expected action: "motorForward".
    - Expected destination state: "Open".
2. From state "Open", execute trigger "unlock".
    - Expected action: none.
    - Expected destination state: "Open".

TC5:
1. From state "Closed", execute trigger "close".
    - Expected action: none.
    - Expected destination state: "Closed".

TC6:
1. From state "Closed", execute trigger "obstruct".
    - Expected action: none.
    - Expected destination state: "Closed".

TC7:
1. From state "Closed", execute trigger "unlock".
    - Expected action: none.
    - Expected destination state: "Closed".

TC8:
1. From state "Closed", execute trigger "open".
    - Expected action: "motorForward".
    - Expected destination state: "Open".
2. From state "Open", execute trigger "obstruct".
    - Expected action: "reversal".
    - Expected destination state: "Blocked".
3. From state "Blocked", execute trigger "open".
    - Expected action: none.
    - Expected destination state: "Blocked".

TC9:
1. From state "Closed", execute trigger "open".
    - Expected action: "motorForward".
    - Expected destination state: "Open".
2. From state "Open", execute trigger "obstruct".
    - Expected action: "reversal".
    - Expected destination state: "Blocked".
3. From state "Blocked", execute trigger "close".
    - Expected action: none.
    - Expected destination state: "Blocked".

TC10:
1. From state "Closed", execute trigger "open".
    - Expected action: "motorForward".
    - Expected destination state: "Open".
2. From state "Open", execute trigger "obstruct".
    - Expected action: "reversal".
    - Expected destination state: "Blocked".
3. From state "Blocked", execute trigger "obstruct".
    - Expected action: none.
    - Expected destination state: "Blocked".

**2 - Transitions for access to a restricted area (with guard conditions)**
A Software allows access to a restricted area when the user successfully logs in. The state information is below:

**States:**
- "NotAuthenticated" (N).
- "Authenticated" (A).

**Events:**
- "login".
- "logout".

**Guard conditions on login:**
- "pwdOk": correct password.
- "!pwdOk": wrong password.

**Actions:**
- "showHome" after successful login.
- "showError" after failed login.
- "clearSession" after logout.

**Valid transitions**:
1. N --login pwdOk / showHome $\to$ A.
2. N --login !pwdOk / showError $\to$ N (*self-loop*).
3. A --logout / clearSession $\to$ N.

The state diagram is shown below:

```mermaid
stateDiagram-v2
    [*] --> NotAuthenticated
    NotAuthenticated --> Authenticated: login [pwdOk] / showHome
    NotAuthenticated --> NotAuthenticated: login [!pwdOk] / showError
    Authenticated --> NotAuthenticated: logout / clearSession
```

The transition table is shown below:

| State \ Event             | login pwdOk               | login !pwdOk                   | logout                            |
| ------------------------- | ------------------------- | ------------------------------ | --------------------------------- |
| **NotAuthenticated (N)**  | Authenticated / showHome  | NotAuthenticated / showError   |                                   |
| **Authenticated (A)**     |                           |                                | NotAuthenticated / clearSession   |

**Transition table testing**

**States coverage**

TC1:
- From state "NotAuthenticated" execute login successfully.
	- Expected action: "showHome".
	- Expected destination state: "Authenticated".

**Valid transitions coverage**

TC1:
1. From state "NotAuthenticated" execute login successfully.
	- Expected action: "showHome".
	- Expected destination state: "Authenticated".
2. From state "Authenticated" execute logout successfully
	- Expected action: "clearSession".
	- Expected destination state: "NotAuthenticated".
3. From state "NotAuthenticated" execute login with a wrong password.
	- Expected action: "showError".
	- Expected destination state: "NotAuthenticated".

**All transitions coverage**

TC1:
1. From state "NotAuthenticated" execute login successfully.
    - Expected action: "showHome".
    - Expected destination state: "Authenticated".
2. From state "Authenticated" execute logout successfully
    - Expected action: "clearSession".
    - Expected destination state: "NotAuthenticated".
3. From state "NotAuthenticated" execute login with a wrong password.
    - Expected action: "showError".
    - Expected destination state: "NotAuthenticated".

**Invalid transitions**

TC2:
1. From state "NotAuthenticated" execute logout.
    - Expected action: none.
    - Expected destination state: "NotAuthenticated".

TC3:
1. From state "NotAuthenticated" execute login successfully
    - Expected action: "showHome".
    - Expected destination state: "Authenticated".
2. From state "Authenticated" execute login successfully
    - Expected action: none.
    - Expected destination state: "Authenticated".

TC4:
1. From state "NotAuthenticated" execute login successfully
    - Expected action: "showHome".
    - Expected destination state: "Authenticated".
2. From state "Authenticated" execute login with a wrong password.
    - Expected action: none.
    - Expected destination state: "Authenticated".

---

## White-box techniques

### Statement testing

**Code statement**
A statement is the elementary unit of program execution: a single line or code command that the processor or interpreter executes.
Examples of statements include a variable assignment, a function call, a *return* statement or a variable increment.
Not all code lines are executable statements: purely descriptive variable declarations, comments, preprocessor directives, empty lines, function signatures without a body... do not count as executable statements.

**Code example**
Consider the following code written in the C language. Let us analyze it to identify its executable statements:

```c
#include <stdio.h>

int max(int a, int b) { // Returns the maximum of 2 integers
    int m;
    if (a > b) {
        m = a;
    } else {
        m = b;
    }
    return m;
}

int main(void) {
    int x;
    int y;
    int z;
    x = 3;
    y = 5;
    z = max(x, y);
    printf("%d\n", z);
    return 0;
}
```

The executable statements are identified in the following table.

| Statement            | Type                                | Notes                                                       |
| -------------------- | ----------------------------------- | ----------------------------------------------------------- |
| *if (a > b)*         | Control                             | Evaluates the condition                                     |
| *m = a;*             | Assignment                          | True branch                                                 |
| *m = b;*             | Assignment                          | False branch                                                |
| *return m;*          | Return                              | Returns the maximum value between *a* and *b*               |
| *x = 3;*<br>*y = 5;* | Assignment                          | *x* and *y* are worth 3 and 5 respectively                  |
| *z = max(x, y);*     | Assignment and function call        | Invokes *max()*                                             |
| *printf("%d\n", z);* | Function call                       | Invokes *printf()*                                          |
| *return 0;*          | Return                              | Returned by *main()*, end of program execution              |

Not all statements contained in the code are executable statements.
Below are the NON-executable statements in the following table.

| Element                                                                                     | Type                                 | Notes                                                                     |
| ------------------------------------------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| *# include <stdio.h>*                                                                       | Preprocessor directive               | Resolved during pre-processing, does not generate executable code at runtime |
| *int max(int a, int b)*                                                                     | Function header                      | Signature declaration; does not produce action at runtime                 |
| *int m;*<br>*int x;*<br>*int y;*<br>*int z;*                                                | Declaration without initialization   | Allocates the variable but does not execute an observable action          |
| *{ ... }* (opening and closing of *max* body)<br>*{ ... }* (opening and closing of *main* body) | Block delimiter                      | Syntactic structure, no execution                                         |
| *} else {*                                                                                  | Delimiter + keyword                  | *else* is part of the *if* structure, not a statement in itself           |
| *int main(void)*                                                                            | Function header                      | Function signature, not executable                                        |
| empty lines                                                                                 | Spacing                              | No content                                                                |
| *// Returns the maximum of 2 integers*                                                      | Comment                              | Ignored by the compiler                                                   |

Some static code analysis tools count declarations with initialization as statements, while others do not.
For this reason, in statement testing it is good practice to explicitly define what is considered an "executable statement".

**Coverage element in statement testing**
In statement testing, the coverage element is the single executable statement.
Coverage is measured as the ratio between the number of statements executed and the total number of executable statements within the program under Test.
To achieve 100% coverage, all statements in the program must be executed at least once.

**Limits of statement testing**
Statement testing has 3 notable theoretical limits to highlight:

1. <u>Achieving 100% statement coverage does not necessarily mean detecting all code defects</u>. Executing a statement containing a defect may cause a failure, but not necessarily: data-dependent defects may not manifest.
		Classic example: a division by zero fails only when the denominator is zero; if Test cases never use zero, the defect remains latent despite 100% coverage.
2. <u>Achieving 100% statement coverage does not mean Testing all decision logic</u>. Indeed, statement coverage does not guarantee having exercised all decision branches.
3. <u>Statement coverage is relatively weak compared to other structural criteria</u>: it is simple to measure and useful as a baseline, but not sufficient alone for Safety-Critical Software.

#### Examples of statement testing
Consider the following code in the C language, highlighting the statements contained within it:

```c
#include <stdio.h>

int max(int a, int b) {
    int m;
    if (a > b) { // I1
        m = a; // I2
    } else {
        m = b; // I3
    }
    return m; // I4
}

int main(void) {
    int x;
    int y;
    int z;
    scanf("%d", &x); // I5
    scanf("%d", &y); // I6
    z = max(x, y); // I7
    printf("%d\n", z); // I8
    return 0; // I9
}
```

The set of executable statements is shown in the following table:

| N.  | Statement            | Notes                |
| --- | -------------------- | -------------------- |
| I1  | *if (a > b)*         | decision in max      |
| I2  | *m = a;*             | true branch          |
| I3  | *m = b;*             | false branch         |
| I4  | *return m;*          | return from max      |
| I5  | *scanf("%d", &x);*   | read x               |
| I6  | *scanf("%d", &y);*   | read y               |
| I7  | *z = max(x, y);*     | call to max          |
| I8  | *printf("%d\n", z);* | print the result     |
| I9  | *return 0;*          | return from main     |
In statement testing, the goal is to exercise all statements at least once. The Software Tester can execute 2 Unit Tests to cover them all.
An example Test Suite is shown below:

TC1:
- Input:
	- x = 3.
	- y = 5.
- Expected output: 5.
Statements covered: I1, I3, I4, I5, I6, I7, I8, I9.
Statements not covered: I2.

TC2:
- Input:
	- x = 5.
	- y = 3.
- Expected output: 5.
Statements covered: I1, I2, I4, I5, I6, I7, I8, I9.
Statements not covered: I3.

In summary, the Test Suite covers all statements, thus achieving 100% statement coverage, as shown in the following table.

| Statement               | TC1 | TC2 | Total covered |
| ----------------------- | :-: | :-: | :-----------: |
| I1 *if (a > b)*         |  T  |  T  |       T       |
| I2 *m = a;*             |  F  |  T  |       T       |
| I3 *m = b;*             |  T  |  F  |       T       |
| I4 *return m;*          |  T  |  T  |       T       |
| I5 *scanf("%d", &x);*   |  T  |  T  |       T       |
| I6 *scanf("%d", &y);*   |  T  |  T  |       T       |
| I7 *z = max(x, y);*     |  T  |  T  |       T       |
| I8 *printf("%d\n", z);* |  T  |  T  |       T       |
| I9 *return 0;*          |  T  |  T  |       T       |

**Exercise variant: limit of statement testing for data-dependent defects**
The theoretical limit remains valid: 100% statement coverage does not guarantee detection of data-dependent defects nor coverage of all decision combinations.
Consider indeed the same previous *max()* functionality but implemented this way:

```c
int max(int a, int b) {
    int m;
    if (a > b) {
        m = a;
    } else if (a < b) { // missing the a == b case
        m = b;
    }
    return m; // if a == b, m is not initialized!
}
```

In this implementation, with "x = y" as inputs, no logic branch assigns a value to *m*.
"return m" returns an undefined value (undefined behavior in C).
The defect manifests only when the input values *x* and *y* coincide.

The previous Test Suite is unable to detect the defect in the code, which therefore remains latent. An additional Test Case with input values equal to each other is needed to detect it.
Moreover, adding another Test Case TC3 does not increase statement coverage because only TC1 and TC2 together guarantee 100% coverage.

#### Specific techniques for data-dependent defects
TC3 is a Test specifically aimed at detecting defects that depend on inputs.
Some specific techniques for identifying data-dependent defects are listed below.

- <u>Boundary Value Analysis and Robustness Testing</u>: boundary values, out-of-range values, zero, equal values. These are techniques that come from *black-box Testing*.
- <u>Special values / edge cases testing</u>: zero, negative values, *NULL*, empty string, overflow, equality.
- <u>Fault injection / Mutation Testing</u>: artificial defects are introduced such as removing a branch, changing ">" to ">="... and it is verified whether the Test Suite detects them. It is a technique for evaluating the effectiveness of Test Cases, not for generation: if a mutation that breaks the "a == b" case is not killed, the Test Suite is weak.
- <u>Property-Based Testing</u>: properties such as "max(a, b) ≥ a" and "max(a, b) ≥ b" and "max(a, a) == a"... are defined and random inputs, including equal values, are generated to look for counterexamples.

### Branch testing

**Code branches**
A branch is a possible outcome of a decision. Every decision point in the code, typically an "if", "else if", "switch", ternary operator, "while"/"for" loop,... generates at least two branches: the True branch and the False branch ("else", or exit from the iterative loop).

**Control flow graph**
A control flow graph is a diagram of the execution flow of a program or function. It is composed of nodes representing basic blocks, i.e. sequences of statements executed consecutively without branching (a block has a single entry and a single exit, except the first and last); oriented edges representing the transfer of control between blocks (an edge from A to B means: after executing A, one can move to B).

A branch is an edge in the control flow graph that starts from a decision node.
Be careful not to confuse:
- <u>Decision</u>: the point where a condition is evaluated (`if (a > b)`);
- <u>Branch</u>: each of the paths the decision can take (true/false);
- <u>Statement</u>: an elementary action executed along a branch.

A control flow graph is very important because it makes decisions and branches visible; it allows calculating statement, branch, condition and path coverage; it helps identify unreachable paths and dead code;

A control flow graph can also be built on pseudocode or high-level logic before the code is executable

**Building a graph**
To create a control flow graph, the following steps can be performed:

1. The code is divided into basic blocks:
    - A block starts after a label, after a decision, after a branch entry point;
    - A block ends before a decision, a jump, a return or an exit point.
2. The blocks are connected with edges that follow the control flow (including true/false of decisions, loops, jumps).
3. An *Entry* node and an *Exit* node are added to standardize the representation.

**Example of building a control flow graph**
Consider the following code in the C language:

```c
#include <stdio.h>

int max(int a, int b) {
    int m;
    if (a > b) { // D1
        m = a; // true branch of D1
    } else {
        m = b; // false branch of D1
    }
    return m;
}

int main(void) {
    int x, y, z;
    scanf("%d", &x);
    scanf("%d", &y);
    if (x < 0 || y < 0) { // D2
        printf("negative\n"); // true branch of D2
    } else {
        z = max(x, y); // false branch of D2
        printf("%d\n", z); // false branch of D2
    }
    return 0;
}
```

To create its graph, we identify the basic blocks. They are shown in the following table:

| Program block               | Content                                            |
| --------------------------- | -------------------------------------------------- |
| **B1**                      | Entry of *main()*, *scanf(x)*, *scanf(y)*          |
| **B2**                      | decision D2: "x < 0 \| y < 0"                      |
| **B3**                      | true branch D2: *printf("negative\n")*             |
| **B4**                      | false branch D2: *z = max(x,y)*; *printf("%d\n", z)* |
| **B5**                      | *return 0* of *main()*; Exit                       |
| **Function block *max()***  | **Content**                                        |
| **M1**                      | *Entry* of *max()*;* int m*;                       |
| **M2**                      | decision D1: "a > b"                               |
| **M3**                      | true branch D1: "m = a"                            |
| **M4**                      | false branch D1: "m = b"                           |
| **M5**                      | *return m*; Exit                                   |

The program graph is shown below:

```mermaid
flowchart TD
    B1["B1: Entry main()<br/>scanf(x), scanf(y)"] --> B2{"B2: (x < 0) || (y < 0)"}
    B2 -->|true| B3["B3: printf(#quot;negative#quot;)"]
    B2 -->|false| B4["B4: z = max(x, y)<br/>printf(z)"]
    B3 --> B5["B5: return 0 / Exit"]
    B4 --> B5

    style B1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style B2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style B3 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style B4 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style B5 fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```

The graph of the *max()* function is shown below:

```mermaid
flowchart TD
    M1["M1: Entry max(a, b)<br/>int m"] --> M2{"M2: (a > b)"}
    M2 -->|true| M3["M3: m = a"]
    M2 -->|false| M4["M4: m = b"]
    M3 --> M5["M5: return m / Exit"]
    M4 --> M5

    style M1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style M2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style M3 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style M4 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style M5 fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```

**Coverage element in branch testing**
The coverage element in branch testing is the single code branch.
Branch coverage is measured as the ratio between the number of branches exercised and the total number of branches present in the code.
To achieve 100% coverage, all code branches must be exercised at least once.

**Advantages of branch testing over statement testing**
The advantages of branch testing over statement testing are numerous and listed below.
- <u>It is a stronger criterion</u>: branch coverage implies statement coverage. If all branches are exercised, all reachable statements are executed. The converse does not hold: one can have 100% statement coverage without covering all branches.
- <u>It detects defects in decision logic, not just in the presence of statements</u>: a branch never executed may contain an error that statement coverage alone does not highlight, such as a wrongly written condition, a missing branch, an action wrong only in one case...
- <u>Better handling of boundary cases</u>: it forces Testing both the true and false case of every decision, reducing data-dependent defects compared to statement coverage alone.
- <u>Useful also in the static phase</u>: it can be applied to pseudocode and control flow graph models, before the code is executable.

**Limits of branch testing**
The disadvantages of branch testing are listed below.
- <u>It does not cover all combinations of conditions</u>: branch coverage treats each decision as a whole. With compound conditions such as "if (a && b || c)", exercising true/false of the decision does not guarantee having Tested all combinations of elementary conditions. Stronger criteria are needed for this.
- <u>It does not guarantee path coverage</u>: two branches can be covered separately but never executed in the same sequence; defects that emerge only from specific sequences of decisions may escape.
- <u>Data-dependent defects not necessarily detected</u>: covering both branches does not guarantee that all boundary values have been tried. The case "x == y" may fall into an already covered branch without the defect manifesting.

#### Example of branch testing
Let us perform branch testing for the code shown below.

```c
#include <stdio.h>

int max(int a, int b) {
    int m;
    if (a > b) { // D1
        m = a; // true branch of D1
    } else {
        m = b; // false branch of D1
    }
    return m;
}

int main(void) {
    int x, y, z;
    scanf("%d", &x);
    scanf("%d", &y);
    if (x < 0 || y < 0) { // D2 (compound condition)
        printf("negative\n"); // true branch of D2
    } else {
        z = max(x, y); // false branch of D2
        printf("%d\n", z); // false branch of D2
    }
    return 0;
}
```

Taking up the control flow graphs, they can be combined as shown below:

```mermaid
flowchart TD
    subgraph Main ["Function main()"]
        B1["B1: Entry main()<br/>scanf(x), scanf(y)"] --> B2{"B2: (x < 0) || (y < 0)"}
        B2 -->|D2: true| B3["B3: printf(#quot;negative#quot;)"]
        B2 -->|D2: false| B4_call["B4a: call max(x, y)"]
        B4_ret["B4b: z = m<br/>printf(z)"] --> B5["B5: return 0 / Exit"]
        B3 --> B5
    end

    subgraph MaxFunc ["Function max(a, b)"]
        M1["M1: Entry max(a, b)<br/>int m"] --> M2{"M2: (a > b)"}
        M2 -->|D1: true| M3["M3: m = a"]
        M2 -->|D1: false| M4["M4: m = b"]
        M3 --> M5["M5: return m / Exit"]
        M4 --> M5
    end

    %% Connections between main and max
    B4_call -.->|a = x, b = y| M1
    M5 -.->|returns m| B4_ret

    %% Main styles
    style B1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style B2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style B3 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style B4_call fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style B4_ret fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style B5 fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95

    %% Max styles
    style M1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style M2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style M3 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style M4 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style M5 fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```

A possible Test Suite implementing branch testing is shown below.

TC1:
- Input:
	- x = -3.
	- y = -5.
- Expected output: "negative".

TC2:
- Input:
	- x = 3.
	- y = 5.
- Expected output: 5.

TC3:
- Input:
	- x = 5.
	- y = 3.
- Expected output: 5.

The following table shows the traceability between code branches and Test Cases.

| Branch                  | TC1 | TC2 | TC3 | Total coverage |
| ----------------------- | --- | --- | --- | -------------- |
| D1 true "a > b"         | N/A | F   | T   | T              |
| D1 false ("a ≤ b")      | N/A | T   | F   | T              |
| D2 true "x<0 \|\| y<0"  | T   | F   | F   | T              |
| D2 false ("x≥0 && y≥0") | F   | T   | T   | T              |

With this Test Suite, 100% branch coverage is achieved

#### Condition coverage
Decision D2 is a compound decision: "x < 0 || y < 0".
Branch coverage requires only that D2 be true and false, not that all elementary conditions be Tested separately:

- "x < 0 true" and "y < 0 false".
- "x < 0 false" and "y < 0 true".
- "x < 0 true" and "y < 0 true".

TC1 covers D2 true only with "x < 0 true" and "y < 0 true", but does not Test the remaining 2 elementary cases.
To also cover the individual conditions, condition coverage would be needed.
In condition testing, the coverage element is the single elementary condition within a decision.

Applying the condition criterion to the previous code, the following Test Suite would be obtained:

TC1:
- Input:
	- x = -3.
	- y = -5.
- Expected output: "negative".

TC2:
- Input:
	- x = 3.
	- y = -5.
- Expected output: "negative".

TC3:
- Input:
	- x = -3.
	- y = 5.
- Expected output: "negative".

TC4:
- Input:
	- x = 3.
	- y = 5.
- Expected output: 5.

TC5:
- Input:
	- x = 5.
	- y = 3.
- Expected output: 5.

The elementary conditions of decision D2 have been Tested, and 100% branch coverage is still achieved.

---

## Experience-based Test techniques

### Error Guessing

Error Guessing is a Test technique based on the Tester's experience, used to anticipate errors, defects and failures.
Error Guessing is a heuristic and experiential technique that leverages the Tester's knowledge to hypothesize where and how the Software might fail, and designs targeted Tests to verify these hypotheses. It is complementary to structural (white-box) and specification-based (black-box) techniques, and particularly useful where specifications and models are weak or incomplete.

**Sources of Tester knowledge**
A Tester can apply the Error Guessing technique by leveraging the following knowledge:
- How the application has worked in the past.
- The types of errors that developers tend to make and the defects that derive from them.
- The types of failures that have occurred in other similar applications.

**Categories of errors/defects/failures**
Error Guessing is guided by a list of possible errors, defects or failures that could occur during the Testing session. The following table shows some examples.

| Category     | Examples                                                  |
| ------------ | --------------------------------------------------------- |
| **Input**    | correct input not accepted, wrong or missing parameters   |
| **Output**   | wrong format, wrong result                                |
| **Logic**    | missing cases, wrong operator                             |
| **Calculation** | wrong operand, wrong calculation                       |
| **Interfaces** | parameter mismatch, incompatible types                  |
| **Data**     | wrong initialization, wrong type                          |

**Applying Error Guessing**
To apply the technique, one can proceed as described below.

1. The Tester creates or acquires a list of possible errors, defects and failures based on experience, historical data on defects/failures, common knowledge on the causes of Software failure.
2. The Tester designs Test Cases that:
    - Identify the defects associated with the hypothesized errors.
    - Make the defects visible.
    - Cause the failures.
3. The Tester executes the Test cases and records the results obtained.

#### Example of Error Guessing

A web registration form has the following fields:

- **Username** (Text).
- **Email** (Text).
- **Password** (password).
- **Confirm password** (password).
- **Age** (number).
- **Register** button.

The specification is written vaguely: *"The user enters the data and clicks Register. The system validates the data and creates the account."*

The specification is deliberately incomplete: this is precisely where Error Guessing shines, because the Tester uses experience to hypothesize typical defects.

To apply Error Guessing, a list of possible problems that may arise is created. An example is shown in the table below.

| Category        | Error/defect hypothesis                                                         | Expected failure                |
| --------------- | ------------------------------------------------------------------------------- | ------------------------------- |
| **Input**       | Empty username accepted                                                         | Account created without name    |
| **Input**       | Email without "@" accepted                                                      | Account with invalid email      |
| **Input**       | Very short password (1 character) accepted                                      | Account with weak password      |
| **Input**       | Negative or non-numeric age accepted                                            | Account with absurd age         |
| **Input**       | Leading/trailing spaces not trimmed                                             | Duplicate username with spaces  |
| **Input**       | Unicode/emoji characters in username                                            | Crash or data corruption        |
| **Input**       | Fields with only spaces                                                         | "Empty" account created         |
| **Logic**       | Confirm password different from password accepted                               | Account with inconsistent password |
| **Logic**       | Double click on "Register" creates two accounts                                 | Duplicate accounts              |
| **Logic**       | Already registered email not detected (case-insensitive)                        | Duplicate accounts              |
| **Calculation** | Boundary age (e.g. exactly 18 years) rejected due to comparison error (">" vs ">=") | Adult user rejected         |
| **Calculation** | Age 0 or 150 accepted                                                           | Implausible data                |
| **Interface**   | Password field shown in plain text                                              | Privacy violation               |
| **Interface**   | Generic error messages or in the wrong language                                 | Confusing UX                    |
| **Data**        | Password stored in plain text in the DB                                         | Security vulnerability          |
| **Data**        | Email stored with different case and duplicated                                 | Duplicates in the DB            |

For each row of the table (thus also ensuring traceability between list and table), a Test Case is designed and executed. Below is an example Test Suite.

TC1 - Empty username
- Action: leave the Username field empty, fill in the other fields, click Register.
- Expected: error message, no account created.
- Hypothesized defect: missing validation on the field.

TC2 - Email without @
- Action: enter "mario.rossi.it" in the Email field, fill in the other fields, click Register.
- Expected: email format error message, no account created.
- Hypothesized defect: too permissive or missing validation regex.

TC3 - Very short password
- Action: enter "a" as Password and "a" as Confirm password, fill in the other fields, click Register.
- Expected: "password too short" error message, no account created.
- Hypothesized defect: minimum length not applied server-side.

TC4 - Negative or non-numeric age
- Action: enter "-5" in the Age field, fill in the other fields, click Register.
- Expected: validation error message, no account created.
- Hypothesized defect: numeric input not validated in range.

TC5 - Leading/trailing spaces not trimmed
- Action: enter " Mario " in the Username field, fill in the other fields, click Register; then try to register "Mario".
- Expected: the first account is created with name "Mario"; the second attempt is rejected as a duplicate.
- Hypothesized defect: missing trim, so " Mario " and "Mario" are considered different.

TC6 - Unicode/emoji characters in username
- Action: enter "Mario😀" in the Username field, fill in the other fields, click Register.
- Expected: correct handling (acceptance with correct storage or explicit rejection with a clear message), no crash.
- Hypothesized defect: crash, data corruption or wrong rendering.

TC7 - Fields with only spaces
- Action: enter "   " in the Username field, fill in the other fields, click Register.
- Expected: validation error message, no account created.
- Hypothesized defect: missing trim, so the field is considered non-empty.

TC8 - Different confirm password
- Action: enter "Abc12345" as Password and "Abc12346" as Confirm password, fill in the other fields, click Register.
- Expected: inconsistency error message, no account created.
- Hypothesized defect: missing comparison or performed only client-side.

TC9 - Double click on Register
- Action: correctly fill in all fields and click twice rapidly on the Register button.
- Expected: only one account is created; any second attempt ignored or blocked.
- Hypothesized defect: lack of idempotence or of an *anti-double-submit* token.

TC10 - Already registered email not detected (case-insensitive)
- Action: register "Mario@Example.com"; then try to register "mario@example.com" with different data.
- Expected: the second attempt is rejected as a duplicate email.
- Hypothesized defect: *case-sensitive* comparison on the database.

TC11 - Boundary age exactly 18 rejected
- Action: enter "18" in the Age field, fill in the other fields, click Register.
- Expected: registration accepted if the requirement is at least 18 years.
- Hypothesized defect: condition written as age > 18 instead of age >= 18.

TC12 - Age 0 or 150 accepted
- Action: enter "0" in the Age field, fill in the other fields, click Register; repeat with "150".
- Expected: validation error message in both cases, no account created.
- Hypothesized defect: age range not validated.

TC13 - Password field shown in plain text
- Action: enter a password in the Password field and observe the field during typing.
- Expected: characters are masked (dots or asterisks).
- Hypothesized defect: wrong input type (Text instead of password).

TC14 - Generic error messages or in the wrong language
- Action: trigger a validation error (such as malformed email) and read the message shown.
- Expected: clear, specific message in the user interface language.
- Hypothesized defect: generic, technical or wrong-language messages.

TC15 - Password stored in plain text in the DB
- Action: register an account with a known password, then inspect the database in the users table.
- Expected: the password is stored as a hash and not in plain text.
- Hypothesized defect: plain-text password storage.

TC16 - Email stored with different case and duplicated
- Action: register "Mario@Example.com", then inspect the database and try a second registration with "mario@example.com".
- Expected: the email is normalized (e.g. all lowercase) and the second attempt is rejected.
- Hypothesized defect: email stored with different case and duplicated in the database.

### Exploratory testing

Exploratory testing is a technique in which the activities of designing, executing and evaluating Tests occur simultaneously, while the Tester learns about the Test object.
One does not start from a complete specification nor from a predefined Test Suite, but rather explores the Software, formulates hypotheses, executes targeted Tests and refines ideas based on what is discovered.

The main characteristics of exploratory testing are:
- Simultaneous learning and Testing. Testing serves to better know the Software, to deepen promising areas and to create Tests for areas not yet covered.
- It is particularly useful when specifications are few, inadequate or obsolete, or when there are strong time pressures.
- It integrates more formal techniques (e.g. equivalence partitioning, boundary values, Error Guessing).
- It works best with expert Testers who know the domain and possess analytical skills, curiosity and creativity.
- It can be structured with Session-Based Testing, in which the exploratory Testing session occurs for a fixed time (*time-boxed*).

Exploratory testing is usually guided by a **Test Charter**.

**Test Charter**
The Test Charter is a short document containing the Testing objectives and guiding the exploratory session.

In a Session-Based approach, generally:
- Exploratory Testing takes place within a defined period of time.
- The Tester uses the Test Charter to guide the exploration.
- The Test Charter objectives can be treated as high-level Test conditions.
- Coverage elements are identified and exercised during the session.
- The session is followed by a debriefing with the Stakeholders.
- The Tester may use a Test Session Sheet to document the steps followed and the discoveries made.

**Structure of a Test Charter**
There is no universal structure for any exploratory Testing session.
A good Test Charter should be short, objective-oriented and sufficiently open to leave room for the Software Tester's creativity.

An example of a useful layout is shown below.

- <u>Title</u>: identifies the session.
- <u>Objective</u>: what is to be explored or verified.
- <u>Area or functionality</u>: where to focus.
- <u>Risks or hypotheses</u>: what is suspected might fail.
- <u>Constraints</u>: time, environment, available data.
- <u>Completion criteria</u>: how to recognize that the session has achieved its objective.
- <u>Notes for Debriefing</u>: what to document.

### Checklist-Based testing

Checklist-Based Testing is a technique in which the Tester designs, implements and executes Tests to cover the Test conditions listed in a **checklist**.

**Checklist**
A checklist is a list of elements to verify, often formulated as questions, built on the Tester's experience, knowledge of what is important to the user and understanding of why and how the software fails.

Main characteristics include:
- Each checklist element must be checkable separately and directly.
- Elements may refer to requirements, graphical interface properties, Quality characteristics or other forms of Test conditions.
- The checklist can support functional and non-functional Testing.
- The checklist should not contain automatically checkable elements, elements more suited as entry or exit criteria, or overly generic elements.
- In the absence of detailed Test Cases, a checklist provides guidelines and a certain degree of consistency.
- High-level checklists give greater coverage but lower repeatability (more variability in actual Testing).
- Checklists should be updated regularly based on defect analysis: less effective elements should be removed over time, new elements should be added for high-severity defects. Overly long checklists should be avoided.

**Creating a checklist**
To create a checklist, one can proceed as described below.

1. <u>Define the scope and type of Testing</u>: functional, non-functional, usability, security, ...
2. <u>Gather sources</u>: experience, requirements, historical defect data, domain knowledge, known heuristics.
3. <u>Formulate the elements clearly</u>: write the elements as clear and verifiable questions, one per line, checkable separately and directly.
4. <u>Remove unsuitable elements</u>: exclude automatic elements, entry/exit criteria and overly generic items.
5. <u>Organize the document</u>: organize by area or category (input, output, logic, interface, data, security) to facilitate use.
6. <u>Review the checklist</u>: validate it with the Team and use it in a pilot session.
7. <u>Update through use</u>: update it periodically based on the defects found and its effectiveness.

#### Example of Checklist-Based Testing
Returning to the previous registration form, the following checklist can be drafted.

**Input**
- □ Does the Username field reject an empty value?
- □ Does the Email field reject a value without "@"?
- □ Does the Password field reject a 1-character password?
- □ Does the Age field reject a negative value?
- □ Does the Age field reject a non-numeric value?
- □ Does the Username field apply trimming of leading and trailing spaces?
- □ Does the Username field reject a value consisting only of spaces?
- □ Does the Username field handle Unicode characters and emoji without crash or data corruption?

**Logic**
- □ Is the confirm password compared with the password and registration rejected if they differ?
- □ Does a double click on the Register button create only one account?
- □ Is an already registered email rejected even if written with a different case (*case-insensitive*)?

**Calculation**

- □ With an age of exactly 18 years, is registration accepted (comparison ">=" and not ">")?
- □ Does the Age field reject the value 0?
- □ Does the Age field reject the value 150?

**Interface**
- □ Does the Password field mask characters during typing?
- □ Are error messages specific, clear and in the interface language?
- □ Do error messages indicate which field is wrong?

**Data**
- □ Is the password stored as a hash and not in plain text in the database?
- □ Is the email normalized (for example, all lowercase) before storage?
- □ Does an email with a different case not create a duplicate in the database?

### Differences between Error Guessing, Exploratory testing and Checklist-Based Testing

Although they may seem similar, the experience-based Testing techniques presented have substantial differences.
These differences are summarized in the following table.

| Aspect                        | Error Guessing                                              | Exploratory testing                                                          | Checklist-Based Testing                                              |
| ----------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Basis**                     | Tester's experience on typical errors, defects and failures | Simultaneous learning with Testing, exploration guided by a Test Charter     | List of elements to verify, formulated as questions                  |
| **Structure**                 | List of error hypotheses, not necessarily formalized        | *Time-boxed* sessions with Test Charter, Session Sheet and Debriefing        | Checklist of elements checkable separately and directly              |
| **When Tests are designed**   | Before or during execution, based on hypotheses             | During the session, while learning about the software                        | Before execution, from the checklist                                 |
| **Documentation**             | List of hypotheses and derived Tests                        | Test Charter, Session Sheet, Debriefing                                      | The checklist itself, with outcome for each element                  |
| **Repeatability**             | Medium, depends on experience and the list                  | Low, exploration varies between sessions                                     | High if elements are specific; low if too generic                    |
| **Coverage**                  | Targeted at hypothesized typical defects                    | Potentially broad but variable                                               | Defined by the checklist elements                                    |
| **Update**                    | The list is enriched with experience and defects found      | Subsequent sessions arise from previous discoveries                          | Checklist updated regularly based on defect analysis                 |
| **Strength**                  | Discovering typical and hard-to-model defects               | Flexibility, learning, areas with weak specifications or tight timelines     | Consistency, guidelines in the absence of detailed Test Cases        |
| **Limit**                     | Depends on Tester competence; not very systematic           | Low repeatability; requires expert Testers                                   | May become too long; generic elements reduce repeatability           |

---