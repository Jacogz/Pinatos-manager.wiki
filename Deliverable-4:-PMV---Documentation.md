# Table of contents
 * [1. Project Requirements](#project-requirements)
 * [2. System Design](#system-design)
   * [2.1 Deployment Diagram](#deployment-diagram)
   * [2.2 Component Diagram](#component-diagram)
   * [2.3 Data Model](#data-model)
 * [3. Usability Analysis](#usability-analysis)
 * [4. Video](#video)

# **Project Requirements**
| **Requirement identifier** | **Requirement Description**                                                                                                                                                     | **Developed (Yes/No)** | **Sprint** |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|------------|
| FR-9                       | Assignment status update: Review                                                                                                                                                | Yes                    | 4          |
| FR-21                      | Batch status visualization                                                                                                                                                      | Yes                    | 3          |
| FR-3                       | The design manager shall provide permitted users with the ability to create, search, update and delete designs and collections.                                                 | Yes                    | 1          |
| FR-7                       | The production manager shall provide admin users with the ability to register third party workshops with their detail and contact information.                                  | Yes                    | 1          |
| FR-5                       | The production manager shall provide permitted users with the ability to create batches of garments and assign them to a third party workshops for production.                  | Yes                    | 2          |
| FR-14                      | The system should provide admin users with the ability to see the history of batches assigned to each third party workshop displaying the delivery and imperfect units details. | Yes                    | 2          |
| FR-6                       | Batch assignment visualization                                                                                                                                                  | Yes                    | 3          |
| FR-8                       | Assignment status update: Recieved/Unrevised                                                                                                                                    | Yes                    | 4          |
| FR-10                      | After a batch is reviewed the inventory manager shall register the input of corresponding units.                                                                                | No                     | N/A        |
| FR-1                       | The system could provide users with the ability to sign in with a user profile using username and password.                                                                     | No                     | N/A        |
| FR-2                       | The system could provide admin users with the ability to create a user with specific permissions to access the information and functionality of any given subsystem             | No                     | N/A        |
| FR-17                      | The production manager could provide permitted users with the ability to create, search, modify and delete supplies                                                             | No                     | N/A        |
| FR-19                      | The production manager could be able to generate production cost register from cross referencing supply, garment and batch information.                                         | No                     | N/A        |

# **System Design**
## **Deployment Diagram**
![Deployment Diagram](https://github.com/user-attachments/assets/d2a5acd1-cb20-4f26-b179-27c6004c795d)
## **Component Diagram**
![Component diagram (3)](https://github.com/user-attachments/assets/30744013-5f8f-4663-86a7-d8d706118429)
## **Data Model**
![Modelo de datos](https://github.com/user-attachments/assets/b30d88b7-9f6a-4490-867b-510ea2c5791e)

# **Usability Analysis**
| **Comment/Observation**                                                   | **Possible Improvement Action**                                                     | **Improvement Implementation** |
|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|--------------------------------|
| El sitio tiene indicadores como las fechas y más que están en inglés      | Implementar Librería de traducción general para asegurar uniformidad en el lenguaje | No                             |
| La pantalla de inicio no tiene nada                                       | Implementar un dashboard general                                                    | No                             |
| Es molesto que la barra lateral colapse cada vez que se presiona un botón | Implementar Barra lateral estática                                                  | No                             |
| Las colecciones son difíciles de distinguir al navegar                    | Implementar imágenes para colecciones                                               | No                             |
| Los diseños se ven irregulares al navegar                                 | Implementar cambios a la interfaz, limitar el tamaño de imagen                      | No                             |
# **Video**
https://youtu.be/_pC1-nrM8UE