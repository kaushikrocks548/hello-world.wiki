# DOMAIN MODEL #

FUNCTIONAL REQUIREMENTS
---------------------------------------

| FR# | Description           | Priority#  |
| ----| ------------------- | --------- |
| FR1 | The employees must be able to create equipment objects with their Equipment No., Equipment Type, Make, model, Sale Price.  | 1 |
| FR2 | The employees must be able to create new customers in the system with the Customer Type, Customer name, address, email, phone no. <br/> a) The employees must be able to mention whether the customer is special bill customer or not when creating the customer.  | 2 | 
| FR3 | The employees must be able to create an Order, work order or a sales order with the Order No., Order Type, Technician, Hours, Amount <br/> a) For a work order the Hours must be the number of hours worked by the Technician <br/> b) For a Sales Order, as nnumber of hours are involved it must always be zero. | 3 |
| FR4 | The employees must be able to edit/modify existing order <br/> a) The employees must be able to change the  | 4 |
| FR5 | The employees must be able to create maintenance contracts with the maintenance duration and maintenance price. <br/> a) The maintenance contract must be tied with only with a work order and not with a sales order<br/> b) The maintenance contract must have a contract type that can only be a planned maintenance or a full maintenance contract | 5 |
| FR6 | The customer must be able to raise a dispute to the system with the dispute description and a dispute priority. | 6 |
| FR7 | The employees must be able to generate the invoice for an order. <br/> a) The invoice must include the equipment(s) associated with the order <br.> b) It must include the contract associated with the order, if present| 7 |
| FR8 | The Technicians must be able to enter the number of hours they worked for on a work order <br/> | 3 |
| FR9 | The employees must be able to keep check/track of the parts available with the dealership <br/> They must be able to see the part number, the quantity available, quantity in use, order associated with the part | 4 |
| FR10 | The employees must be able to enter new parts into the system, again with the part number, the quantity available, the quantity in use | 8 |

NON-FUNCTIONAL REQUIREMENTS
----------------------------

| NFR# | Description | Definition | Operationalization |
| ----| ------------------- |----------|---------------|
| NFR1 | Usability | The system must be user-readable, have attractive UI, easy to understand, and intuitive. | Features must be easily visible, the employees must be able to clearly see all the functions, e.g. Have a function just to create the work order, or just the invoice. Another example, the users must be able to edit/modify objects like orders, equipment, customers.
| NFR2 | Excellent Customer Support | The system must allow the customers to contact the support and also raise a dispute when needed | There must be a support email, number where the customer can raise issues or questions. The customer must be able to create disputes.
| NFR3 | Price Accuracy | The customer must be able to see the accurate price for their order | The invoice must be accessible to the customer, the calculations in the invoice like the price of the work or the equipment must be clearly mentioned in the invoice, the customer must be able to see the services/equipment that he is charged for |

CONSTRAINTS
------------
C# | Description |
---|-------------|
C1 | Budget constraints. The budget of the company to make this application is $100,000 so we need to fulfill the requirements within this. |
C2 | To have the high availability, and scalability we will need to make use of cloud services which are costly and difficult to integrate. |
C3 | Proper Testing will require a lot of test users, we do not have such a large user base or customer base to do so. |
C4 | The application needs to go live in the next 12 months, so we need to plan accordingly. |
C5 | The security constraints and demands are tough to meet up to but necessary. |

BRAINSTORMING RESULTS
----------------------

| Noun | Verb  | Noun/Verb/Phrase|
|------|-------|-----------------|
| Employee | Creates | Equipment Object
| Employee | Creates | Customer|
| Employee | Creates | Order |
| Employee | Edits/Modifies | Order |
| Employee | Creates| Contracts |
| Customer | Raises | Dispute |
| Employee | Generates | Invoice |
| Technician | Enters | Number of Hours in a Work Order |
| Employee | Enters | Parts Information |
| Employee | Tracks | Available Parts |
| Equipment Object | | |
| Eq No. | | |
| Make | | |
| Model | | |
| Equipment Type | | |
| Sale Price | | | 
| Customer | | |
| Customer Name | | |
| Customer Type | | |
| Address | | |
| Phone No. | | |
| Special Bill | | |
| Order | | |
| Work Order | | |
| Sales Order | | |
| Order No. | | |
| Order Type | | |
| Technician | | |
| Hours |  | |
| Amount | | |
| Maintenance Contract | | |
| Maintenance Price | | |
| Maintenance Duration | | |
| Contract Type | | |
| Full Maintenance Contract | | |
| Planned Maintenance Contract | | |
| Dispute | | |
| Dispute Description | | |
| Dispute Priority | | |
| Invoice | | |
| Part | | |
| Part Number | | |
| Quantity Available | | |
| Quantity In Use | | |


Classification Results
-----------------------

Classes/Attributes
------------------

Classes | Attributes |
-------|-------------|
Customer | Customer Number<br/> Name <br/> Age <br/> Address <br/> Phone Number <br/> Email <br/> Driving License |
Car | Car ID <br/> Make <br/> Model <br/> Serial No_ <br/> License Plate Number <br/> isAvailable <br/> Location |
Booking | Booking ID <br/> Duration <br/> Car ID(s) <br/> Estimated Amount <br/> Invoiced Amount |
Invoice | Invoice Number <br/> Customer Number <br/> Cars ID(s) <br/> Amount Charged |
Contract | Contract Number <br/> Type <br/> Frequency <br/> Amount |
Employee | Employee Number <br/> Position </br> Name <br/> Age <br/> Address <br/> Phone Number <br/> Email <br/> |
Dispute | Dispute Number <br/> Customer Number <br/> Booking ID <br/> Dispute Reason <br/> Dispute Description |

Associations
-------------

| Noun | Association | Noun / Association Class |
| -----|-------------|-----|
| Customer | Rents | Car |
| Customer | views | Invoice |
| Customer | Includes | Contract |
| Customer | sees | Car |
| Customer | modifies | Booking |
| Customer | Contacts | Customer Support |
| Customer | creates | Dispute |

DOMAIN MODEL
------------

![Domain Model](https://user-images.githubusercontent.com/41428751/225510618-3145e958-8414-4dc9-9190-faa3f299ab6d.jpg)

# USE CASE MODEL #

ABSTRACT USE CASES
------------------

| ID | ABSTRACT USE CASE |
|----|-------------------|
| UC1 | Attach a Part to the Work Order |
| UC2 | Create an Equipment Object |
| UC3 | Create a Dispute |
| UC4 | Generate the Invoice |
| UC5 | Attach Maintenance Contract |
| UC6 | Record Work Order Hours |

HIGH-LEVEL USE CASES
---------------------

| ID | HIGH - LEVEL USE CASE |
|----|-----------------------|
| UC1 | TUCBW: This use case begins when the employee checks the Parts Number to be attached <br/> TUCEW: This use case ends when the employee is able to see the part number attached to the work order |
| UC2 | TUCBW: This use case begins when the employee selects the create equipment object functionality <br/> TUCEW: The employee is able to see the equipment object registered in the system |
| UC3 | TUCBW: This use case begins when the customer selects the "Create Dispute" functionality <br/> TUCEW: This use case ends when the customer is able to see the dispute number that is created |
| UC4 | TUCBW: This use case begins when the employee selects the functionality to "Generate an invoice" <br/> TUCEW: This use case ends when the employee is able to view the invoice generated along with the details |
| UC5 | TUCBW: This use case begins when the employee selects the functionality to create a contract. <br/> TUCEW: This use case ends when the employee is able to see the Contract Number attached to the order |
| UC6 | TUCBW: The Technician open the work order <br/> The Technician is able to see the Hours added to the work order

EXPANDED USE CASE
-----------------------------------------

**UC1**: Attach a Part to the Work Order <br/>
*Precondition*: There must be an existing work order before adding the part

| Actor: Employee | Material Handling Dealership System |
|-----------------|-------------------|
| 1. TUCBW: This use case begins when the employee checks the Parts Number to be attached | 2. The system gets the request and pops up the window showing the parts information |
| 3. The employee selects the functionality to edit/modify an existing work order | 4. The system receives the request and opens the window showing the work order details |
| 4. The employee adds the part to the work order by entering the part number, and then finishes editing the work order | 5. The system saves this information to the work order, and sends a message saying that the work order was modified successfully.
| 6. TUCEW: The employee is able to see the equipment object registered in the system | |

*Post-condition*: The part must be added to the work order, and the quantity available for the part must be reduced by one

**UC2**: Create an Equipment Object <br/>
*Precondition*: The system should be up and running.

| Actor: Employee | Material Handling Dealership System |
|-----------------|-------------------|
| 1. TUCBW: This use case begins when the employee selects the create equipment object functionality | 2. The system gets this request and opens up the Equipment Object Card showing the details to be filled |
| 3. The employee enters the information mentioning the Equipment Number, Make, Model, Sale Price and clicks on create | 4. The system receives the request and saves the information for the equipment object and sends a message saying that the object was created successfully. |
| 4. TUCEW: The employee is able to see the equipment object registered in the system | |

*Post-condition*: The new Equipment Object must be stored into the system storage for future use.

**UC3**: Create a Dispute <br/>
*Precondition*: The customer must be present in the system's storage.

| Actor: Customer | Material Handling Dealership System |
|-----------------|-------------------|
| 1. TUCBW: This use case begins when the customer selects the "Create Dispute" functionality | 2. The system gets this request and opens up the Dispute for the customer along with the number, to enter the dispute description |
| 3. The customer enters the dispute description | 4. The system saves the description, and prompts the user to enter the priority |
| 5. The customer enters the priority of the dispute and submits the request | 6. The system saves the priority and saves the dispute
| 4. TUCEW: This use case ends when the customer is able to see the dispute number that is created | |

*Postcondition*: The Dispute must be saved to the storage for further actions.

**UC4**: Generate the Invoice <br/>
*Precondition*: An order must have been created for the invoice to be generated.

| Actor: Employee | Material Handling Dealership System |
|-----------------|-------------------|
| 1. TUCBW: This use case begins when the employee selects the functionality to "Generate an invoice" | 2. The system gets this request and prompts the user to enter the order no. against which the invoice is to be generated |
| 3. The employee enters the order number as requested by the system | 4. The system then generates the invoice based on the contents of the order and asks the employee to review the information before creating the invoice |
| 4. The employee verifies the information, makes any changes if required and submits the invoice | 5. The system receives the request and generates the invoice with all the price calculations already made as per the order. |
| 6. TUCEW: This use case ends when the employee is able to view the invoice generated along with the details | |

**Post-condition**: The system must store the invoice and associate the order number with it.

**UC5**: Attach Maintenance Contract <br/>
*Precondition*: A work order must be existing in the system.

| Actor: Employee | Material Handling Dealership System |
|-----------------|-------------------|
| 1. TUCBW: This use case begins when the employee selects the functionality to create a contract. | 2. The system gets this request and opens up a Maintenance Contract and asks for the Type of Contract to be created |
| 3. The employee specifies the contract type | 4. The system creates the contract and the price associated with it according to the type entered. |
| 5. The employee then selects the functionality to attach the contract to the work order | 6. The system asks for the order number to which the contract needs to be attached.
| 6. The employee gives the order number | 7. The system attaches the contract number to the order
| 8. TUCEW: This use case ends when the employee is able to see the Contract Number attached to the order | |

**Post-condition: The system must save the contract number and map it to the work order.

Use Case Diagram
----------------

![Use Case Model Updated](https://user-images.githubusercontent.com/41428751/225514243-8dd3b561-b7d6-4bd8-8f8f-0ae52a25489b.jpg)


Functional Requirement and Usecase Traceability Matrix
------------------------------------------------------

**Traceability Matrix**

| Requirement ID | Requirement Priority | UC1 | UC2 | UC3 | UC4 | UC5 | UC6 |
|----------------|----------------------|-----|-----|-----|-----|-----|-----|
| FR1 | 2 | N | Y | N | N | N | N |
| FR2 | 5 | N | N | N | N | N | N |
| FR3 | 6 | N | N | N | Y | N | N |
| FR4 | 7 | N | N | N | N | Y | N |
| FR5 | 1 | Y | N | N | N | N | N |
| FR6 | 9 | N | N | Y | N | N | N |
| FR7 | 10 | N | N | N | N | N | N |
| FR8 | 3 | N | N | N | N | N | Y |
| FR9 | 4 | N | N | N | N | N | N |
| FR10 | 8 | N | N | N | N | N | N |
| | Use Case Score | 1 | 2 | 9 | 6 | 7 | 3 |
