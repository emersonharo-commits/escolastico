//Para crear las tablas de sistema escolastico yo utilice XAMPP y en mi base de datos cree le primera tabla que se llama alumnos y en el SQL lo puse asi:
CREATE DATABASE escolastico;

USE escolastico;

CREATE TABLE alumnos (
    id_alumno INT AUTO_INCREMENT PRIMARY KEY,
    nombres VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    correo VARCHAR(150) NOT NULL,
    telefono VARCHAR(20),
    estado ENUM('Activo','Inactivo') DEFAULT 'Activo',
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
//Y realice este procedimiento con la tabla de asistencias de la siguiente manera:
CREATE TABLE asistencias (
    id_asitencias INT AUTO_INCREMENT PRIMARY KEY,
    materia VARCHAR(100) NOT NULL,
    creditos INT NOT NULL,
    horas_credito INT NOT NULL,
    numero_faltas INT DEFAULT 0,
    horas_faltas INT DEFAULT 0,
    porcentaje_asistencia DECIMAL(5,2) DEFAULT 0,
    porcentaje_inasistencia DECIMAL(5,2) DEFAULT 0,
    id_alumno INT NOT NULL,

    FOREIGN KEY (id_alumno)
    REFERENCES alumnos(id_alumno)
    ON DELETE CASCADE
    ON UPDATE CASCADE
);
//De esa manera va a estar relacionada con la primera tabla de alumnos
//Tambien use lo mismo para la tabla de notas, lo hice de la siguiente manera:
CREATE TABLE notas (
    id_nota INT AUTO_INCREMENT PRIMARY KEY,
    materia VARCHAR(100) NOT NULL,
    nota1 DECIMAL(5,2) NOT NULL,
    nota2 DECIMAL(5,2) NOT NULL,
    nota3 DECIMAL(5,2) NOT NULL,
    npromedio DECIMAL(5,2),
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    id_alumno INT NOT NULL,

    FOREIGN KEY (id_alumno)
    REFERENCES alumnos(id_alumno)
    ON DELETE CASCADE
    ON UPDATE CASCADE
);

Y de esa manera cree las 3 tablas en el SQL
