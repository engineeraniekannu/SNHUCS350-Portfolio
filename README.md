# CS 350: Emerging Systems Architectures and Technologies
## Project Portfolio

**Student:** Aniekan Udoessien  
**Course:** CS 350  
**Projects:** Module 5 Morse Code Communication System and Module 7 Thermostat Prototype

## Project Overview

This repository includes two projects I completed for CS 350, showcasing my understanding of embedded systems, hardware interfaces, state machines, and software development for physical computing devices. Both were built with Python on a Raspberry Pi and use hardware components such as LEDs, push buttons, and an LCD display.

### Project 1: Morse Code Communication System (Module 5)

The first project was to develop a Morse code communication system using a Raspberry Pi, two LEDs, a push button, and a 16x2 LCD. A state machine controls the visual transmission of Morse code messages.

Whenever the user presses the physical button, the system alternates between the messages SOS and OK. The red LED indicates a Morse code dot, and the blue LED indicates a dash. The application also uses the correct timing intervals between dots, dashes, and letters to transmit each message according to Morse code conventions. The LCD shows the message being transmitted.

This project offered hands-on experience with GPIO programming, hardware event handling, state machine implementation, and coordinating software with physical hardware.

### Project 2: Thermostat Prototype (Module 7)

The second project focused on developing a thermostat prototype that monitors temperature and responds to user-defined settings. The application uses a Raspberry Pi, an AHTx0 temperature sensor, three push buttons, two LEDs, and a 16x2 LCD display.

The thermostat has three operating states: OFF, HEAT, and COOL, with a state machine managing transitions between them. Users can use the physical buttons to cycle through the modes and raise or lower the desired temperature.

The LEDs show the thermostat's operating status: red for heating and blue for cooling. They pulse when the measured temperature calls for heating or cooling, then stay lit when the corresponding temperature condition is met.

The LCD shows the current date and time, temperature, operating mode, and setpoint. The application also periodically sends the thermostat’s status - including its current state, measured temperature, and setpoint - to a temperature server via the Raspberry Pi's serial interface.

This project combined several course concepts, including sensor integration, GPIO programming, state machines, multithreading, serial communication, and hardware interface development.

## Project Reflection

### 1. What did you do particularly well?

One area where I excelled was implementing state machines to manage both applications’ behavior. In the Morse code project, I used distinct states for dots, dashes, and the timing intervals needed to transmit messages. In the thermostat project, I implemented OFF, HEAT, and COOL states, enabling the system to respond appropriately to user input and temperature readings.

I also did a good job integrating multiple hardware components into one cohesive application. The thermostat project was especially valuable because it involved coordinating temperature readings, button inputs, LED indicators, LCD updates, and serial communication. I brought these components together while keeping responsibilities clearly separated within the application.

### 2. Where could you improve?

I could make my code more organized and modular by separating hardware interactions, business logic, and application control into independent components. While classes helped organize functionality, further separation would make each component easier to test, maintain, and reuse.

I could also strengthen error handling and resource management, especially during hardware initialization, sensor communication, and serial connectivity. More comprehensive exception handling, for example, would help the applications remain resilient when a hardware component is unavailable or communication fails.

Another area for improvement is adding automated unit and integration tests. These would help verify application behavior without relying solely on manual testing with the physical hardware.

### 3. What tools and/or resources are you adding to your support network?

These projects gave me hands-on experience with several tools and technologies that I plan to continue using in future embedded systems work:

- **Python:** A programming language for implementing application logic and interacting with hardware.
- **Raspberry Pi:** An embedded computing platform for running applications and interfacing with physical components.
- **GPIO Zero:** Python library for controlling LEDs and handling physical button inputs.
- **Adafruit CircuitPython Libraries:** Used to connect with the temperature sensor and LCD display.
- **Python State Machine Library:** Defines application states, events, and transitions.
- **PySerial:** Enables serial communication between the Raspberry Pi and an external server.
- **Git and GitHub:** Used to manage source code, track versions, and maintain a professional development portfolio.

I also plan to keep using official Python, Raspberry Pi, and hardware component documentation to troubleshoot issues and learn about new technologies.

### 4. What skills from this project will be particularly transferable to other projects and/or coursework?

The skills gained through these projects will be valuable in other areas of computer science and software engineering.

First, understanding state machines and event-driven programming is useful when developing applications that respond to changing conditions or user interactions. These concepts apply to embedded systems, backend services, workflow automation, and other software applications.

Second, working with hardware interfaces deepened my understanding of how software interacts with physical devices. My experience with GPIO, sensors, LEDs, and serial communication gives me a strong foundation for exploring Internet of Things (IoT) applications and other connected systems.

Third, implementing multithreading showed me how independent operations can run concurrently. This knowledge applies to backend application development, especially asynchronous processing and systems that need to handle multiple operations efficiently.

Finally, troubleshooting hardware and software integration issues strengthened my problem-solving skills. Understanding how system components interact will help me in future software engineering projects involving APIs, databases, messaging systems, and distributed applications.

### 5. How did you make this project maintainable, readable, and adaptable?

I made the projects easier to maintain by grouping related functionality into classes and methods instead of putting all the application logic in one block of code.

For example, I added a `ManagedDisplay` class to both projects to handle LCD display initialization, updates, and cleanup. This keeps display functionality separate from the main application logic.

I also used state machine classes (`CWMachine` and `TemperatureMachine`) to organize application behavior into well-defined states and transitions. This made the applications easier to understand and let me manage each behavior through a dedicated method.

Additionally, I used descriptive variable and method names, comments, and a DEBUG flag to make the code easier to understand and troubleshoot.

The projects are also adaptable, with key configurations and behaviors defined through variables, dictionaries, and dedicated methods. For instance, the Morse code project uses a dictionary to map characters to their Morse code representations, so it can support additional messages without changing the underlying LED control logic. Likewise, the thermostat has a configurable temperature setpoint and separate methods for changing operating modes and updating LED indicators.

The architecture could still be improved, especially through further modularization and automated testing. However, these design decisions established a useful foundation for maintaining and extending the applications.

## Conclusion

CS 350 gave me the chance to move beyond software that runs only on a computer and explore how software interacts with physical hardware. Through the Morse code communication system and thermostat prototype, I gained hands-on experience with embedded programming, hardware interfaces, state machines, sensor integration, multithreading, and serial communication.

These projects deepened my understanding of how hardware architecture affects software application performance. More importantly, they gave me practical skills to build on in future coursework and professional software engineering projects, especially in embedded systems, IoT, and distributed application development.

Both projects mark important milestones in my growth as a computer science student and will be valuable references in my professional portfolio.
