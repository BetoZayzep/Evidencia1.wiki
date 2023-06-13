Clase MainApp:

Propósito: Es la clase principal que contiene el método main y representa la aplicación en sí.
Descripción de métodos y variables:
main: El método principal que ejecuta el programa. Carga los datos existentes de doctores, pacientes y citas desde los archivos CSV y muestra un menú de opciones para interactuar con la aplicación.
loadDoctors(): Método privado que carga los datos de los doctores desde el archivo CSV doctors.csv.
saveDoctors(): Método privado que guarda los datos de los doctores en el archivo CSV doctors.csv.
loadPatients(): Método privado que carga los datos de los pacientes desde el archivo CSV patients.csv.
savePatients(): Método privado que guarda los datos de los pacientes en el archivo CSV patients.csv.
loadAppointments(): Método privado que carga los datos de las citas desde el archivo CSV appointments.csv.
saveAppointments(): Método privado que guarda los datos de las citas en el archivo CSV appointments.csv.
findDoctorById(String id): Método privado que busca un doctor por su identificador y devuelve una instancia de la clase Doctor si se encuentra, o null si no.
findPatientById(String id): Método privado que busca un paciente por su identificador y devuelve una instancia de la clase Patient si se encuentra, o null si no.
Clase Doctor:

Propósito: Representa a un doctor y almacena su información.
Descripción de métodos y variables:
Variables:
id: String que representa el identificador único del doctor.
name: String que representa el nombre completo del doctor.
specialization: String que representa la especialización del doctor.
Constructor Doctor(String id, String name, String specialization): Crea una nueva instancia de la clase Doctor con los valores proporcionados para el identificador, nombre y especialización.
Métodos:
getId(): Devuelve el identificador del doctor.
getName(): Devuelve el nombre del doctor.
getSpecialization(): Devuelve la especialización del doctor.
Clase Patient:

Propósito: Representa a un paciente y almacena su información.
Descripción de métodos y variables:
Variables:
id: String que representa el identificador único del paciente.
name: String que representa el nombre completo del paciente.
Constructor Patient(String id, String name): Crea una nueva instancia de la clase Patient con los valores proporcionados para el identificador y nombre.
Métodos:
getId(): Devuelve el identificador del paciente.
getName(): Devuelve el nombre del paciente.
Clase Appointment:

Propósito: Representa una cita médica y almacena su información.
Descripción de métodos y variables:
Variables:
id: String que representa el identificador único de la cita.
dateTime: Objeto LocalDateTime que representa la fecha y hora de la cita.
reason: String que representa el motivo de la cita.
doctor: Objeto de la clase Doctor que representa al doctor relacionado con la cita.
patient: Objeto de la clase Patient que representa al paciente relacionado con la cita.
Constructor Appointment(String id, LocalDateTime dateTime, String reason, Doctor doctor, Patient patient): Crea una nueva instancia de la clase Appointment con los valores proporcionados para el identificador, fecha y hora, motivo, doctor y paciente.
Métodos:
getId(): Devuelve el identificador de la cita.
getDateTime(): Devuelve la fecha y hora de la cita.
getReason(): Devuelve el motivo de la cita.
getDoctor(): Devuelve el objeto Doctor relacionado con la cita.
getPatient(): Devuelve el objeto Patient relacionado con la cita.




