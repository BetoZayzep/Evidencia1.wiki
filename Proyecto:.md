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

Diagrama de clases:

                             +------------------+
                             |    MainApp       |
                             +------------------+
                             | - doctors: List<Doctor>
                             | - patients: List<Patient>
                             | - appointments: List<Appointment>
                             | - DOCTORS_FILE_PATH: String
                             | - PATIENTS_FILE_PATH: String
                             | - APPOINTMENTS_FILE_PATH: String
                             +------------------+
                             | + main(args: String[]): void
                             | + loadDoctors(): void
                             | + saveDoctors(): void
                             | + loadPatients(): void
                             | + savePatients(): void
                             | + loadAppointments(): void
                             | + saveAppointments(): void
                             | + findDoctorById(id: String): Doctor
                             | + findPatientById(id: String): Patient
                             +------------------+

                             ^                  ^
                             |                  |
                             |                  |
                             |                  |
                             |                  |
                             |                  |
                             |                  |
                             |                  |
                             |                  |
                             |                  |
                             |                  |
                             v                  v

+------------------+           +-----------------+         +----------------+        +-----------------+
|     Doctor       |           |    Patient      |         |   Appointment  |        |   LocalDateTime|
+------------------+           +-----------------+         +----------------+        +-----------------+
| - id: String     |           | - id: String    |         | - id: String   |        |                 |
| - name: String   |           | - name: String |         | - dateTime: LocalDateTime| |                 |
| - specialization: String |   |                 |         | - reason: String |        |                 |
+------------------+           +-----------------+         | - doctor: Doctor|        |                 |
| + Doctor(id: String,      |   |                 |         | - patient: Patient|       |                 |
|     name: String,         |   |                 |         +----------------+        |                 |
|     specialization:      |   |                 |         | + getId(): String |        |                 |
|     String)              |   |                 |         | + getDateTime(): LocalDateTime| |                 |
| + getId(): String      |   |                 |         | + getReason(): String |   |                 |
| + getName(): String  |      |                 |         | + getDoctor(): Doctor |   |                 |
| + getSpecialization(): |   |                 |         | + getPatient(): Patient|  |                 |
|     String)             |    |                 |         +-----------------+       |                 |
+-------------------+          +-----------------+        +-----------------+       +-----------------+



Pseudocodigo:

Clase Doctor:
    - id: String
    - name: String
    - specialization: String

    Constructor Doctor(id, name, specialization)

    Método getId(): String
    Método getName(): String
    Método getSpecialization(): String

Clase Patient:
    - id: String
    - name: String

    Constructor Patient(id, name)

    Método getId(): String
    Método getName(): String

Clase Appointment:
    - id: String
    - dateTime: LocalDateTime
    - reason: String
    - doctor: Doctor
    - patient: Patient

    Constructor Appointment(id, dateTime, reason, doctor, patient)

    Método getId(): String
    Método getDateTime(): LocalDateTime
    Método getReason(): String
    Método getDoctor(): Doctor
    Método getPatient(): Patient

Clase MainApp:
    - doctors: Lista de Doctor
    - patients: Lista de Patient
    - appointments: Lista de Appointment
    - DOCTORS_FILE_PATH: String
    - PATIENTS_FILE_PATH: String
    - APPOINTMENTS_FILE_PATH: String

    Método main(args: String[]):
        cargarDoctores()
        cargarPacientes()
        cargarCitas()

        scanner = Nuevo Scanner(System.in)
        exit = false

        mientras no exit:
            Imprimir "===== Sistema de Administración de Citas ====="
            Imprimir "1. Dar de alta doctor"
            Imprimir "2. Dar de alta paciente"
            Imprimir "3. Crear cita"
            Imprimir "0. Salir"
            Imprimir "Ingrese una opción: "
            opción = scanner.nextInt()
            scanner.nextLine()

            switch opción:
                caso 1:
                    Imprimir "Ingrese el identificador del doctor: "
                    doctorId = scanner.nextLine()
                    Imprimir "Ingrese el nombre completo del doctor: "
                    doctorName = scanner.nextLine()
                    Imprimir "Ingrese la especialidad del doctor: "
                    doctorSpecialization = scanner.nextLine()
                    doctor = Nuevo Doctor(doctorId, doctorName, doctorSpecialization)
                    doctors.agregar(doctor)
                    guardarDoctores()
                    Imprimir "Doctor dado de alta exitosamente."
                caso 2:
                    Imprimir "Ingrese el identificador del paciente: "
                    patientId = scanner.nextLine()
                    Imprimir "Ingrese el nombre completo del paciente: "
                    patientName = scanner.nextLine()
                    patient = Nuevo Patient(patientId, patientName)
                    patients.agregar(patient)
                    guardarPacientes()
                    Imprimir "Paciente dado de alta exitosamente."
                caso 3:
                    Imprimir "Ingrese el identificador de la cita: "
                    appointmentId = scanner.nextLine()
                    Imprimir "Ingrese la fecha y hora de la cita (formato: yyyy-MM-dd HH:mm): "
                    dateTimeString = scanner.nextLine()
                    Imprimir "Ingrese el motivo de la cita: "
                    reason = scanner.nextLine()

                    Imprimir "Ingrese el identificador del doctor: "
                    doctorIdInput = scanner.nextLine()
                    selectedDoctor = encontrarDoctorPorId(doctorIdInput)

                    Imprimir "Ingrese el identificador del paciente: "
                    patientIdInput = scanner.nextLine()
                    selectedPatient = encontrarPacientePorId(patientIdInput)

                    si selectedDoctor no es nulo y selectedPatient no es nulo:
                        dateTime = convertirStringAFechaHora(dateTimeString)
                        appointment = Nuevo Appointment(appointmentId, dateTime, reason, selectedDoctor, selectedPatient)
                        appointments.agregar(appointment)
                        guardarCitas()
                        Imprimir "Cita creada exitosamente."
                    sino:
                        Imprimir "Doctor o paciente no encontrado. Intente nuevamente."
                caso 0:
                    exit = true
                default:
                    Imprimir "Opción inválida. Intente nuevamente."

            Imprimir una línea en blanco

    Método cargarDoctores():
        intentar:
            lector = Nuevo CSVReader(Nuevo FileReader(DOCTORS_FILE_PATH))
            mientras haya siguiente línea en lector:
                línea = leer siguiente línea
                si longitud de línea es igual a 3:
                    id = línea[0]
                    name = línea[1]
                    specialization = línea[2]
                    doctor = Nuevo Doctor(id, name, specialization)
                    doctors.agregar(doctor)
        capturar IOException o CsvValidationException:
            Imprimir "Error al leer el archivo de doctores: " + mensaje de error

    Método guardarDoctores():
        intentar:
            escritor = Nuevo CSVWriter(Nuevo FileWriter(DOCTORS_FILE_PATH))
            para cada doctor en doctors:
                línea = [doctor.getId(), doctor.getName(), doctor.getSpecialization()]
                escribir línea en escritor
        capturar IOException:
            Imprimir "Error al guardar el archivo de doctores: " + mensaje de error

    Método cargarPacientes():
        intentar:
            lector = Nuevo CSVReader(Nuevo FileReader(PATIENTS_FILE_PATH))
            mientras haya siguiente línea en lector:
                línea = leer siguiente línea
                si longitud de línea es igual a 2:
                    id = línea[0]
                    name = línea[1]
                    patient = Nuevo Patient(id, name)
                    patients.agregar(patient)
        capturar IOException o CsvValidationException:
            Imprimir "Error al leer el archivo de pacientes: " + mensaje de error

    Método guardarPacientes():
        intentar:
            escritor = Nuevo CSVWriter(Nuevo FileWriter(PATIENTS_FILE_PATH))
            para cada paciente en patients:
                línea = [patient.getId(), patient.getName()]
                escribir línea en escritor
        capturar IOException:
            Imprimir "Error al guardar el archivo de pacientes: " + mensaje de error

    Método cargarCitas():
        intentar:
            lector = Nuevo CSVReader(Nuevo FileReader(APPOINTMENTS_FILE_PATH))
            mientras haya siguiente línea en lector:
                línea = leer siguiente línea
                si longitud de línea es igual a 6:
                    id = línea[0]
                    dateTime = convertirStringAFechaHora(línea[1])
                    reason = línea[2]
                    doctorId = línea[3]
                    patientId = línea[4]

                    doctor = encontrarDoctorPorId(doctorId)
                    patient = encontrarPacientePorId(patientId)

                    si doctor no es nulo y patient no es nulo:
                        appointment = Nuevo Appointment(id, dateTime, reason, doctor, patient)
                        appointments.agregar(appointment)
                    sino:
                        Imprimir "Error al cargar la cita. Doctor o paciente no encontrado."
        capturar IOException o CsvValidationException:
            Imprimir "Error al leer el archivo de citas: " + mensaje de error

    Método guardarCitas():
        intentar:
            escritor = Nuevo CSVWriter(Nuevo FileWriter(APPOINTMENTS_FILE_PATH))
            para cada appointment en appointments:
                línea = [
                    appointment.getId(),
                    appointment.getDateTime().toString(),
                    appointment.getReason(),
                    appointment.getDoctor().getId(),
                    appointment.getPatient().getId()
                ]
                escribir línea en escritor
        capturar IOException:
            Imprimir "Error al guardar el archivo de citas: " + mensaje de error

    Método encontrarDoctorPorId(id: String): Doctor
        para cada doctor en doctors:
            si doctor.getId() es igual a id:
                devolver doctor
        devolver nulo

    Método encontrarPacientePorId(id: String): Patient
        para cada paciente en patients:
            si paciente.getId() es igual a id:
                devolver paciente
        devolver nulo

    Método convertirStringAFechaHora(dateTimeString: String): LocalDateTime
        intentar:
            formato = Nuevo SimpleDateFormat("yyyy-MM-dd HH:mm")
            fecha = formato.parse(dateTimeString)
            calendar = Nuevo GregorianCalendar()
            calendar.setTime(fecha)
            devolver LocalDateTime.of(
                calendar.get(Calendar.YEAR),
                calendar.get(Calendar.MONTH) + 1,
                calendar.get(Calendar.DAY_OF_MONTH),
                calendar.get(Calendar.HOUR_OF_DAY),
                calendar.get(Calendar.MINUTE)
            )
        capturar ParseException:
            Imprimir "Error al convertir la cadena de fecha y hora."
            devolver nulo


