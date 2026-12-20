# DESIGN AND CONSTRUCTION OF SCHOOL TIMETABLE BELL WITH DISPLAY

**Project Authors:**
Habila Solomon Jauro

**Institution:** Abubakar Tafawa Balewa University, Bauchi, Nigeria

**Department:** Electrical and Electronics Engineering

**Project Year:** October 2025

## Abstract

This project presents the design and construction of a school timetable bell with display, aimed at automatically ringing a school bell according to a predefined timetable.

The system integrates a Real-Time Clock (RTC) module, a microcontroller, a wireless transceiver and a display for time and period information.

The transmitter compares the programmed timetable with the actual time and sends wireless signals to the receiver to activate the bell.

The project investigates the application of embedded systems and wireless communication in automating school timetable management.

## 1. Project Aim and Objectives

The main aim is to design and construct a school timetable bell with display using a microcontroller.

The objectives are:

1. To design the system prototype.
2. To design a school timetable with scheduled timings.
3. To ring the school bell at the appropriate time.
4. To display the current time and period information.

## 2. Hardware Components

The components discussed and used in the project include:

- ATmega328 microcontroller.
- Arduino controller boards.
- NRF wireless transceiver.
- DS3231 Real-Time Clock.
- Liquid Crystal Display (LCD).
- Relay.
- Power supply circuit.
- Electric bell.
- Connecting components.

## 3. System Operation

The project consists of a transmitting section and a receiving section.

### Transmitter

The transmitter uses a microcontroller, RTC, LCD and wireless transmission module.

The controller checks the time and programmed schedule, displays the relevant information and sends a signal to the receiver.

### Receiver

The receiving section uses a microcontroller and wireless receiver to receive the transmitted signal and activate the bell output.

## 4. Design and Implementation

The design and implementation are presented in Chapter Three of the original project report.

The report includes the transmitter and receiver block diagrams, power supply design, circuit diagrams, system flowchart and timetable configuration.

## 5. Testing and Results

The following measurements were recorded during testing:

| Test                            | Recorded result         |
| ------------------------------- | ----------------------- |
| DC voltage without load         | 5.08 V                  |
| DC voltage under load           | 5.02 V                  |
| Wireless communication distance | 21 metres               |
| RTC time difference             | Approximately 2 minutes |

The measured wireless distance was below the designed 100-metre range. The report also discusses the RTC time difference and the limitations encountered during implementation.

## 6. Conclusion

The project demonstrates the design and construction of a prototype school timetable bell with display using a microcontroller, real-time clock and wireless communication.

The original report explains the challenges encountered during implementation, including program errors and limitations in achieving the intended complete automatic bell operation.

## 7. Recommendations

The original report recommends proper troubleshooting by qualified personnel and further improvements to the transmitter and receiver design.

## 8. Original Project Documentation

The complete academic report, including its literature review, design calculations, circuit diagrams, testing, results, references and appendices, is provided in this repository.

## 9. Source Code

The transmitter and receiver programs are documented in Appendix C of the original report.

## 10. Authors

**Habila Solomon Jauro**
**Abdulrahman Aliyu**

Electrical and Electronics Engineering
Abubakar Tafawa Balewa University, Bauchi, Nigeria.

**Project completed: October 2025.**
