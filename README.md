## Codigo de instituto

´´´sql
CREATE DATABASE IF NOT EXISTS Instituto_Educativo;
USE Instituto_Educativo;

CREATE TABLE alumnos (
    id_alumno INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    dni VARCHAR(15) UNIQUE,
    fecha_nacimiento DATE,
    telefono VARCHAR(20),
    email VARCHAR(100),
    direccion VARCHAR(150),
    fecha_ingreso DATE,
    estado ENUM('Activo','Inactivo','Egresado')
    DEFAULT 'Activo'
);

CREATE TABLE profesores (
    id_profesor INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    dni VARCHAR(15) UNIQUE,
    telefono VARCHAR(20),
    email VARCHAR(100),
    especialidad VARCHAR(100),
    fecha_contratacion DATE,
    estado ENUM('Activo','Inactivo')
    DEFAULT 'Activo'
);

CREATE TABLE directivos (
    id_directivo INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    dni VARCHAR(15) UNIQUE,
    telefono VARCHAR(20),
    email VARCHAR(100),
    cargo VARCHAR(50),
    fecha_designacion DATE
);

CREATE TABLE personal (
    id_personal INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    dni VARCHAR(15) UNIQUE,
    telefono VARCHAR(20),
    puesto VARCHAR(80),
    fecha_contratacion DATE
);

CREATE TABLE cursos (
    id_curso INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(30) NOT NULL,
    nivel VARCHAR(50),
    orientacion VARCHAR(80)
);

CREATE TABLE divisiones (
    id_division INT AUTO_INCREMENT PRIMARY KEY,
    id_curso INT NOT NULL,
    nombre VARCHAR(10) NOT NULL,
    turno ENUM('Mañana','Tarde','Vespertino'),

    FOREIGN KEY (id_curso)
    REFERENCES cursos(id_curso)
);

CREATE TABLE aulas (
    id_aula INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(30) NOT NULL,
    capacidad INT,
    tipo VARCHAR(50),
    ubicacion VARCHAR(100),
    estado ENUM('Disponible','Ocupada','Mantenimiento')
    DEFAULT 'Disponible'
);

CREATE TABLE materias (
    id_materia INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL,
    descripcion TEXT,
    carga_horaria INT
);

CREATE TABLE profesor_materia (
    id_asignacion INT AUTO_INCREMENT PRIMARY KEY,
    id_profesor INT NOT NULL,
    id_materia INT NOT NULL,
    id_division INT NOT NULL,

    FOREIGN KEY (id_profesor)
    REFERENCES profesores(id_profesor),

    FOREIGN KEY (id_materia)
    REFERENCES materias(id_materia),

    FOREIGN KEY (id_division)
    REFERENCES divisiones(id_division)
);

CREATE TABLE ciclo_lectivo (
    id_ciclo INT AUTO_INCREMENT PRIMARY KEY,
    anio YEAR NOT NULL UNIQUE,
    fecha_inicio DATE,
    fecha_fin DATE,
    estado ENUM('Planificado','En curso','Finalizado')
);

CREATE TABLE inscripciones (
    id_inscripcion INT AUTO_INCREMENT PRIMARY KEY,
    id_alumno INT NOT NULL,
    id_division INT NOT NULL,
    id_ciclo INT NOT NULL,
    fecha_inscripcion DATE,

    FOREIGN KEY (id_alumno)
    REFERENCES alumnos(id_alumno),

    FOREIGN KEY (id_division)
    REFERENCES divisiones(id_division),

    FOREIGN KEY (id_ciclo)
    REFERENCES ciclo_lectivo(id_ciclo),

    UNIQUE (id_alumno, id_ciclo)
);

CREATE TABLE horarios (
    id_horario INT AUTO_INCREMENT PRIMARY KEY,
    id_asignacion INT NOT NULL,
    id_aula INT NOT NULL,
    dia_semana VARCHAR(15),
    hora_inicio TIME,
    hora_fin TIME,

    FOREIGN KEY (id_asignacion)
    REFERENCES profesor_materia(id_asignacion),

    FOREIGN KEY (id_aula)
    REFERENCES aulas(id_aula)
);

CREATE TABLE asistencia (
    id_asistencia INT AUTO_INCREMENT PRIMARY KEY,
    id_alumno INT NOT NULL,
    fecha DATE NOT NULL,
    estado ENUM('Presente','Ausente','Tarde','Justificado'),

    FOREIGN KEY (id_alumno)
    REFERENCES alumnos(id_alumno)
);

CREATE TABLE calificaciones (
    id_calificacion INT AUTO_INCREMENT PRIMARY KEY,
    id_alumno INT NOT NULL,
    id_asignacion INT NOT NULL,
    nota DECIMAL(4,2),
    fecha DATE,
    periodo VARCHAR(30),
    observaciones TEXT,

    FOREIGN KEY (id_alumno)
    REFERENCES alumnos(id_alumno),

    FOREIGN KEY (id_asignacion)
    REFERENCES profesor_materia(id_asignacion)
);

CREATE TABLE puestotrabajo(
id_puestotrabajo INT AUTO_INCREMENT PRIMARY KEY,
id_directivo INT,
id_personal INT,
horarios TIME,
dia_semanal ENUM('Lunes', 'Martes', 'Miercoles', 'Jueves', 'Viernes'),

FOREIGN KEY (id_directivo) REFERENCES directivos(id_directivo),
FOREIGN KEY (id_personal) REFERENCES personal(id_personal)
);

SELECT * FROM puestotrabajo;
SELECT * FROM alumnos;
SELECT * FROM profesores;
SELECT * FROM directivos;
SELECT * FROM personal;
SELECT * FROM cursos;
SELECT * FROM divisiones;
SELECT * FROM aulas;
SELECT * FROM materias;
SELECT * FROM horarios;
SELECT * FROM asistencia;
SELECT * FROM calificaciones;
SELECT
    a.nombre,
    a.apellido,
    c.nombre AS curso,
    d.nombre AS division
FROM alumnos a
JOIN inscripciones i
    ON a.id_alumno = i.id_alumno
JOIN divisiones d
    ON i.id_division = d.id_division
JOIN cursos c
    ON d.id_curso = c.id_curso;


´´´
