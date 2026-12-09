# 3.1 Required States and Modes

Definitions of state and mode:

- **STATE**: a persistent, qualitative internal condition of the CSCI that determines its response to stimuli, independently of recent history (net of state transitions).
- **MODE**: an operational configuration or set of rules/parameters that modulates the behavior of the CSCI within the same state.

<u>No requirements are required to be written. This paragraph is purely descriptive.</u>

# 3.2 CSCI Capabilities Requirements

This paragraph shall be divided into subsections 3.2.1, 3.2.2, 3.2.3, ... for each of the identified CSCI capabilities.

Definition of capability:

- **CAPABILITY**: a behavior or function of the CSCI performed in response to an internal or external stimulus, which produces an observable and concrete result for an actor (user, the system, the mission, etc.).

## 3.2.x "CSCI Capability" <--- Custom

This paragraph is modeled to describe a generic CSCI capability. It is necessary to:

- Clearly identify the CSCI capability.
- Collect the requirements associated with that functionality.

Types of requirements:

- **Required behaviour**: requirements on the specific behaviors that the CSCI must exhibit in response to certain inputs or under certain conditions.
- **Time constraints**: requirements related to timing, constraints, and temporal performance of the CSCI.
- **Accuracy and precision**: Requirements on the accuracy and/or precision of the data processed or produced by the CSCI.
  - *Accuracy*: how "close" the measured or calculated value, taken individually, is to the true value.
  - *Precision*: how "close" the measured or calculated values are to each other, regardless of whether they are accurate or not.
- **Error handling**: specify how the CSCI must act in the presence of out-of-nominal-range values, invalid inputs, unexpected conditions, and how it must handle the associated errors.
- **Continuity of operations**: requirements that guarantee uninterrupted operation during normal operations, under the expected conditions.
- **Continuity of operations (emergency)**: requirements that guarantee uninterrupted operation during normal operations, but under extreme or emergency conditions.
- **Capacities (how much/many)**: requirements on the volumes, quantities, dimensions, and capacities that the CSCI must handle under the expected conditions.
- **Priorities**: Requirements on the order of importance or the precedence to be assigned to the activities performed by the CSCI in case of concurrency.
- **Sequencing**: Definition of a predetermined order in which the CSCI must perform operations or events must occur.
- **Allowable deviations on operating conditions**: Requirements on the tolerances or deviations allowed from nominal values, under certain circumstances.

# 3.3 CSCI external interface requirements

This paragraph shall be divided into subparagraphs 3.3.1, 3.3.2, 3.3.3, .... each for every EXTERNAL interface of the CSCI

Definition:

- **EXTERNAL INTERFACE**: the boundary between the CSCI and an external entity, which may be software, hardware, a human user..., through which information and messages governed by a protocol shared by both parties flow

## 3.3.1 Interface identification and diagrams

This paragraph itemizes in detail all the external interfaces foreseen by the CSCI.

For each identified external interface, it is necessary to:

- Assign the interface a unique identifier.
- Indicate which external entities communicate through that interface, with:
  - Name,
  - Number,
  - Version,
  - References to the interface documentation.
- Indicate whether the interface is fixed (because it is legacy, COTS, ...) or under development in parallel with the CSCI.
- Draw appropriate diagrams that visualize the interface in question.

No requirements are required to be written. This paragraph is purely descriptive.

## 3.3.x "Project-unique identifier of interface" <--- Custom

This paragraph is modeled so as to collect all the requirements allocated to an external interface of the CSCI. Furthermore, this paragraph must be further divided into subparagraphs to organize the external interface requirements into logical and coherent blocks.

In general, the structure of the first part of the paragraph is as follows:

- Identification of the interface, exactly as done in the previous paragraph 3.3.1 Interface Identification and diagrams,
- Identification of the external entity that communicates with the CSCI through the interface,
- If applicable, reference one or more notable external interface documents.

The second part is organized into subparagraphs. No precise and rigid subdivision is imposed, but a logical and coherent one with the characteristics and aspects of the interface being considered is sufficient.

Types of requirements:

- **Interface priority**: specify the level of importance that the CSCI must assign to the management of the interface relative to other activities.
- **Type of interface**: specify the type of interface. Examples reported in the standard: real-time data transfer, storage-and-retrieval of data...
- **Individual data**: Requirements on the characteristics of the data exchanged through the interface, taken individually, that the CSCI must handle. Examples reported by the standard are name, type, size, unit of measure, range, accuracy, frequency, security...
- **Data assemblies**: Requirements on the characteristics of the data exchanged through the interface, taken collectively, that the CSCI must handle. Examples of data structures reported in the standard are records, messages, files, screens...
- **Communication requirements**: Requirements on the aspects of the physical/logical communication link, such as bands, frequencies, media, message formatting, flow control, transfer speed, and routing.
- **Communication protocols**: Specify the protocols that govern the transfer of information through the interface. Packets, error control, synchronization, and status reporting are considered.
- **Compatibility**: software, hardware, and physical compatibility requirements between the CSCI and the external entities that communicate through the interface.

# 3.4 CSCI internal interface requirements

This paragraph is dedicated to INTERNAL interface requirements, and may be organized in exactly the same way as was done for the previous section.

Definition:

- **INTERNAL INTERFACE**: points of interaction between two or more components of the CSCI (referred to as CSCs) through which information, data, or signals are exchanged according to rules defined internally and not exposed outside the CSCI.

In the common case where all internal interfaces are left to the design, the standard requires this to be explicitly stated.

# 3.5 CSCI Internal Data Requirements

This paragraph contains the requirements for the data reserved for the CSCI, possibly considering databases and data files, which are historized within it. If the designer is left free to define the internal interfaces and also the characteristics of the historized data, then the standard requires this to be explicitly stated in this paragraph.

Types of requirements:

- **Individual Data**: specify the characteristics of each individual datum stored internally. Consider names, types, format, units, range, accuracy, precision, constraints, sources, recipients...
- **Set of data**: specify the characteristics of composite data structures. Consider records, tables, files, arrays, views...
- **Medium and data structure**: requirements on the physical medium on which the data are stored and on the physical/logical structure of the data structures on it.
- **Persistance of data**: requirements on data persistence, specifying how long they must be retained, update, deletion, and archiving policies.
- **Privacy/Security of data**: security requirements, which indicate the permissions to access and manipulate the data internal to the CSCI and the security mechanisms to be implemented.
- **Time constraints**: specify temporal constraints, frequency, volume, or sequence for accessing, updating, or processing internal data.
- **Data Relationship**: define how the data structures are related to each other, ordered, or indexed.

# 3.6 Adaptation Requirements

This paragraph collects the requirements related to data dependent on the installation of the CSCI on the target machine and to variable operational parameters.

Types of requirements:

- **Installation-dependent data**: requirements related to data that may vary depending on the physical site or installation environment, which the CSCI must be able to acquire or use. Examples include geographic coordinates, network configurations...
- **Variable operational parameters**: requirements that define the configuration parameters of the CSCI that may change according to operational needs, and that the CSCI must allow to be manipulated without recompilation.

# 3.7 Safety Requirements

This paragraph collects the requirements related to the safety of the CSCI. In general, "safety" is the ability of a system not to cause harm to the environment, people, or things surrounding it in the event of failures or errors. Safety is protecting the world from the system in case of malfunctions.

Types of requirements:

- **Safeguards for inadvertent actions**: requirements that specify in detail the preventive actions that the CSCI must perform to prevent the human operator or the CSCI itself from inadvertently carrying out harmful commands.
- **Safeguards for non-actions**: requirements that specify in detail the preventive actions that the CSCI must perform to prevent the human operator or the CSCI itself from omitting the execution of a critical action.

# 3.8 Security and Privacy Requirements

This paragraph collects the requirements related to the security and privacy of the CSCI. "Security" is the ability of a system to resist malicious actions and to protect the integrity, confidentiality, and availability of the data it contains. Data "privacy" is a different concept, and is the ability of the system to limit access to and sharing of data to the users who interact with it.

Types of requirements:

- **Security/privacy environment**: specify the operational context in terms of threats, classification, risk levels...
- **Security/privacy type and degree**: specify the nature and intensity of the protection measures to be adopted: encryption, authentication, access controls...
- **Security/privacy risks**: specify the specific cybersecurity risks that the CSCI must resist.
- **Security/privacy safeguards**: requirements on the technical/organizational countermeasures that the CSCI must adopt to reduce the risks of breaking-through.
- **Security/privacy policy**: requirements on the rules, policies, and security standards that the CSCI must adopt.
- **Security/privacy accountability**: requirements on the traceability mechanisms, data logging, and accountability for the actions performed within the CSCI.
- **Security/privacy certification**: define the criteria, procedures, or standards that the CSCI must have in order to be certified as a satisfactory and reliable software system from the security and privacy points of view.

# 3.9 CSCI Environment Requirements

This paragraph collects the requirements related to the software or hardware environment in which the CSCI is immersed and must operate. It is important to emphasize that the section limits itself to defining the characteristics of the operational environment required for the CSCI, confining itself to general context aspects. The details of resource usage are reserved for the next section.

Types of requirements:

- **Computer Hardware**: define the hardware on which the CSCI must be executed or with which it must interface. Examples include processor, memory, peripherals...
- **Operating System**: define the operating system, versions, patches, or specific configurations required for the operation of the CSCI.

# 3.10 Computer Resource Requirements

This paragraph is directly divided into subparagraphs as follows:

## 3.10.1 Computer Hardware Requirements

This paragraph asks to outline the quantitative and qualitative technical specifications of the hardware, once introduced in the previous paragraph.

Types of requirements:

- **Number of equipments**: requirements on the number of each type of hardware requirement needed for the operation of the CSCI.
- **Equipment's type**: requirements on the specific type of hardware of each hardware component
- **Equipment's size**: requirements on the physical dimensions of the hardware.
- **Equipment's capacity**: requirements on the storage capacities, computing power, bandwidth... of each hardware component.
- **Main memory**: requirements on the characteristics of the RAM or cache memory of the system.
- **Auxiliary storage**: requirements on the characteristics of fixed memory (SSD, hard disk, tape...) for persistent storage.
- **Processors**: requirements on the type, number of cores, frequency, and other characteristics of the CPU on which the CSCI is executed.
- **I/O devices**: requirements on the characteristics of the input and output peripherals necessary for the CSCI.
- **Communications/network**: requirements on the characteristics of network devices such as switches, routers, firewalls, NICs that the CSCI needs.

## 3.10.2 Computer Hardware Resource Utilization Requirements

This paragraph is specialized in the requirements for the utilization of the hardware resources available to the CSCI.

Types of requirements:

- **Maximum processor capability**: specifies the maximum limit of CPU utilization that the CSCI cannot exceed under nominal conditions. It may be expressed in terms of time or percentage.
- **Maximum allowable use of RAM memory capacity**: specifies the maximum limit of RAM memory occupancy that the CSCI may occupy under nominal conditions.
- **Maximum allowable use of I/O capacity**: specifies the maximum limit of utilization of the input and output peripherals. Examples include read and write bandwidth on serial ports, data acquisition speed from sensors...
- **Maximum allowable use of auxiliary storage**: specifies the maximum limit of utilization of the non-volatile memory space.
- **Maximum allowable use of communications/network capacity**: Specifies the maximum limit of bandwidth or simultaneous connections that the CSCI may use on the network.
- **Resource measurement conditions**: specifies the load, state, duration... conditions under which hardware resource utilizations must be measured to guarantee test repeatability.

## 3.10.3 Computer Software Requirements

This paragraph asks to list requirements on the software dependencies of the CSCI.

Types of requirements:

- **Database Management Systems**: requirements on the DBMS necessary for the management of the internal and persistent data of the CSCI.
- **Communications/network Software**: requirements for the software that handles network communication, required by the CSCI.
- **Utility Software**: requirements on generic support software, necessary for the operation of the CSCI.
- **Input and equipment simulators**: requirements on simulation software necessary to test or make the CSCI function in the absence of physical hardware.
- **Test Software**: requirements on the software testing tools to qualify the CSCI.
- **Manufacturing Software**: requirements for additional software to be inserted, which must be present in the production environment to support the CSCI.

## 3.10.4 Computer Communications Requirements

This last paragraph requires additional requirements, which are added to those already expressed in section 3.3 regarding external interfaces, on network communication and data transmission.

Types of requirements:

- **Geographic locations**: specify the physical locations that must be interconnected through the communication of the CSCI.
- **Configuration and Network Topology**: define the network architecture and the configuration of the nodes. Examples include star, ring, mesh...
- **Transmission Techniques**: specify the data transmission modes. Examples include synchronous, asynchronous, broadcast, multicast, full-duplex...
- **Data Transfer Rates**: define the minimum or nominal data transfer speed on the network.
- **Gateways**: specify the characteristics of gateways or interconnection nodes between different networks.
- **Required system use times**: define the time windows in which the CSCI must be operational and available for communications.
- **Type of data**: specify the nature of the data that the CSCI must transmit or receive.
- **Volume of data**: specify the average or maximum quantity of data that the CSCI must send or receive per unit of time.
- **Time boundaries**: specify temporal constraints for the data sending and receiving operations of the CSCI.
- **Peak volumes of data**: define the maximum volume of data that the CSCI must handle under peak conditions.
- **Diagnostic features**: specify the diagnosis, monitoring, and testing capabilities of the network that the CSCI must provide.

# 3.11 Software Quality Factors

This paragraph collects requirements related to software quality, identified in the contract or derived from a higher-level specification. Such requirements must be purely quantitative and measurable.

Types of requirements:

- **Functionality**: the ability of the CSCI to perform all the functions required in the specifications, correctly and completely.
- **Reliability**: the ability of the CSCI to provide correct and consistent results continuously, with a low failure rate.
- **Maintanability**: the degree of ease with which the CSCI can be corrected, modified, or updated to remove defects or adapt to new needs.
- **Availability**: the ability of the CSCI to be accessible and operational when required, minimizing downtime.
- **Flexibility**: the ability of the CSCI to be easily adapted to changing requirements or new operational needs.
- **Portability**: the degree of ease with which the CSCI can be transferred from one hardware/software environment to another.
- **Reusability**: the ability of the CSCs to be employed in applications or contexts different from their original ones.
- **Testability**: the ease with which the CSCI can be verified through testing, with the possibility of isolating and observing individual components.
- **Usability**: the degree of ease with which end users can learn and use the CSCI effectively and efficiently.

# 3.12 Design and Implementation Constraints

This paragraph collects all the requirements that constrain the designer in the realization and implementation of the CSCI. Aspects to be taken into consideration are architectural software or hardware constraints, constraints on standards and programming languages, and flexibility and scalability constraints.

Types of requirements:

- **Particular CSCI architecture**: requirements that impose the adoption of a particular pre-defined software architecture. Examples include microservices, layered, event-driven...
- **Architecture's requirements**: define general characteristics or constraints on the architecture. Examples include redundancy, decoupling, modularity...
- **Required databases**: specify the type or system of database that must be used. Examples include relational, vector NoSQL...
- **Other software units**: specify libraries, frameworks, modules that must be integrated into the CSCI.
- **Use of standard/military components**: requirements on the use of industry-standard components to ensure interoperability.
- **Use of Product Line**: requirements that impose the use of components from the Product Line (of MBDA).
- **Government/acquirer-furnished property**: requirements that impose the use of third-party software and COTS HW.
- **Particular Design and implementation standards**: define the norms and guidelines to be followed in the design phases of the CSCI architecture.
- **Programming Languages**: specify the programming languages to be used.
- **Anticipated Areas of Growth**: requirements that identify future domains or functionalities for which the CSCI must be prepared.

# 3.13 Personnel-related requirements

This paragraph collects all the requirements related to the personnel engaged in the development of the CSCI and to human factors engineering (HFE).

Types of requirements:

- **Personnel count**: specifies the number of operators necessary to use or support the CSCI under nominal operating conditions.
- **Skills levels**: define the minimum skills, knowledge, and certifications required of personnel to be able to employ the CSCI.
- **Duty-cycles**: indicate the activity cycles or work/rest times foreseen for the personnel who use or maintain the CSCI.
- **Training needs**: specify the initial or continuous training needs for the personnel who use or maintain the CSCI.
- **Number of simultaneous users**: indicates the maximum number of users who can employ the CSCI without compromising its operation.
- **Help features**: specifies whether the CSCI must provide its user with an instruction manual for use, or interactive assistance.
- **Capabilities and limitations of humans**: requirements on the adaptation of the CSCI to the physical and cognitive characteristics of its user.
- **Foraseeble human errors under normal conditions**: require that the CSCI be designed so as to reduce the probability of human error in its use, under nominal conditions.
- **Foraseeble human errors under extreme conditions**: specify behaviors of the CSCI to be adopted when the human operator is under stress, fatigued, or in emergency conditions.
- **Error messages**: specify the characteristics of error messages at the user interface, such as color, duration, information reported, positioning.
- **Critical indicators of keys**: define the position and/or logic of the elements on the user interface to avoid accidental activation.
- **Auditory signals**: specify the use, type, intensity, duration, and frequency of sound signals emitted by the CSCI to attract the operator's attention.

# 3.14 Training-related requirements

This paragraph collects any additional training software, integrated within the main CSCI, for training on the use of the CSCI.

# 3.15 Logistics-related requirements

This paragraph collects all the requirements of the CSCI of a purely logistical scope.

Types of requirements:

- **Maintenance**: specify the set of activities and procedures necessary to keep the CSCI in operational conditions throughout its life cycle, after it has been delivered to the final customer.
- **Software Support**: define all the resources, tools, and services necessary to support the customer in the use of the CSCI after its delivery.
- **System support modes**: indicate how logistical support must be provided, specifying aspects such as support levels, response times, communication channels, or support documentation.
- **Supply-system requirements**: requirements on supply-chain activities, the availability of spare parts, ordering processes, stocks, and warehouse management for the CSCI and its associated HW/SW components.
- **Impact on existing facilities**: describe how the introduction or use of the CSCI may affect buildings, physical networks, power supply, air conditioning systems, physical spaces, cabling, or other existing infrastructures.
- **Impact on existing equipment**: specify how the CSCI interacts with, or influences the operation of, existing HW equipment.

# 3.16 Other requirements

This paragraph collects any requirements not covered by the previous sections.

# 3.17 Packaging requirements

This paragraph collects any requirements for the delivery of the CSCI.

Types of requirements:

- **Packaging**: specify how the CSCI must be physically packaged for delivery, including the physical media to be used and the protection methods adopted.
- **Labeling**: define the information to be reported on the labels applied to the physical media. Generally, the information contained on the labels includes identification codes, versions, dates, or instructions.
- **Handling for delivery**: indicate the precautions to be observed during operations such as transport, handling, or storage to avoid physical damage, data deterioration, or security/privacy breaches.

# 3.18 Precedence and criticality of requirements

In this paragraph, it is asked to define an arbitrary order for the requirements. Some possibilities include:

- **Order of importance**: from most important to least important.
- **Order of criticality**: from most critical to least critical (Safety/Security/Privacy).
- **Order of implementation**: from the first requirement to be satisfied to the last.

<u>No requirements are required to be written. This paragraph is purely descriptive.</u>
