## Codigo de enfermedades

CREATE DATABASE IF NOT EXISTS Historia_Enfermedades;
USE Historia_Enfermedades;

CREATE TABLE enfermedades (
    id_enfermedad INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    tipo VARCHAR(50),
    descripcion TEXT,
    forma_transmision VARCHAR(150)
);

CREATE TABLE provincias (
    id_provincia INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL UNIQUE,
    region VARCHAR(50)
);

CREATE TABLE epidemias (
    id_epidemia INT AUTO_INCREMENT PRIMARY KEY,
    id_enfermedad INT NOT NULL,
    nombre_evento VARCHAR(120),
    anio_inicio INT NOT NULL,
    anio_fin INT,
    lugar_principal VARCHAR(100),
    casos_aproximados BIGINT,
    fallecimientos_aproximados BIGINT,
    descripcion TEXT,

    FOREIGN KEY (id_enfermedad)
    REFERENCES enfermedades(id_enfermedad)
);

CREATE TABLE eventos_provincia (
    id_evento INT AUTO_INCREMENT PRIMARY KEY,
    id_epidemia INT NOT NULL,
    id_provincia INT NOT NULL,
    observaciones TEXT,

    FOREIGN KEY (id_epidemia)
    REFERENCES epidemias(id_epidemia),

    FOREIGN KEY (id_provincia)
    REFERENCES provincias(id_provincia)
);

CREATE TABLE fuentes (
    id_fuente INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(200) NOT NULL,
    institucion VARCHAR(150),
    anio_publicacion INT,
    enlace VARCHAR(500)
);

CREATE TABLE epidemia_fuente (
    id INT AUTO_INCREMENT PRIMARY KEY,
    id_epidemia INT NOT NULL,
    id_fuente INT NOT NULL,

    FOREIGN KEY (id_epidemia)
    REFERENCES epidemias(id_epidemia),

    FOREIGN KEY (id_fuente)
    REFERENCES fuentes(id_fuente),

    UNIQUE (id_epidemia, id_fuente)
);

INSERT INTO enfermedades
(nombre, tipo, descripcion, forma_transmision)
VALUES
('Colera', 'Bacteriana',
 'Enfermedad infecciosa intestinal.',
 'Agua o alimentos contaminados'),

('Fiebre amarilla', 'Viral',
 'Enfermedad viral transmitida por mosquitos.',
 'Picadura de mosquito infectado'),

('Poliomielitis', 'Viral',
 'Enfermedad infecciosa que puede afectar el sistema nervioso.',
 'Principalmente via fecal-oral'),

('Gripe A H1N1', 'Viral',
 'Infeccion respiratoria causada por el virus influenza A H1N1.',
 'Gotitas y particulas respiratorias'),

('COVID-19', 'Viral',
 'Enfermedad respiratoria causada por el coronavirus SARS-CoV-2.',
 'Principalmente particulas respiratorias'),

('Tuberculosis', 'Bacteriana',
 'Enfermedad infecciosa que afecta principalmente los pulmones.',
 'Aire'),

('Dengue', 'Viral',
 'Enfermedad transmitida por mosquitos infectados.',
 'Picadura de mosquito Aedes');

INSERT INTO provincias (nombre, region)
VALUES
('Buenos Aires', 'Centro'),
('Corrientes', 'NEA'),
('Santa Fe', 'Centro'),
('Cordoba', 'Centro'),
('Entre Rios', 'Centro'),
('Misiones', 'NEA'),
('Chaco', 'NEA'),
('Formosa', 'NEA'),
('Salta', 'NOA'),
('Jujuy', 'NOA'),
('Tucuman', 'NOA'),
('Mendoza', 'Cuyo'),
('San Juan', 'Cuyo'),
('San Luis', 'Cuyo'),
('La Pampa', 'Patagonia'),
('Neuquen', 'Patagonia'),
('Rio Negro', 'Patagonia'),
('Chubut', 'Patagonia'),
('Santa Cruz', 'Patagonia'),
('Tierra del Fuego', 'Patagonia');

INSERT INTO epidemias
(id_enfermedad, nombre_evento, anio_inicio, anio_fin,
 lugar_principal, casos_aproximados,
 fallecimientos_aproximados, descripcion)
VALUES

(1, 'Epidemias de colera del siglo XIX',
 1867, 1868, 'Buenos Aires',
 NULL, NULL,
 'Brotes de colera que se extendieron por distintas regiones del pais.'),

(2, 'Epidemia de fiebre amarilla',
 1871, 1871, 'Buenos Aires',
 NULL, 13614,
 'Una de las mayores catastrofes sanitarias de la historia de Buenos Aires.'),

(2, 'Brote de fiebre amarilla en Corrientes',
 1871, 1871, 'Corrientes',
 NULL, NULL,
 'Brote que precedio a la gran epidemia de Buenos Aires.'),

(3, 'Epidemia de poliomielitis',
 1956, 1956, 'Argentina',
 6496, NULL,
 'Epidemia de poliomielitis registrada en Argentina.'),

(4, 'Pandemia de gripe A H1N1',
 2009, 2009, 'Argentina',
 NULL, NULL,
 'Argentina fue afectada por la pandemia mundial de influenza A H1N1.'),

(5, 'Pandemia de COVID-19',
 2020, 2023, 'Argentina',
 NULL, NULL,
 'Emergencia sanitaria causada por el coronavirus SARS-CoV-2.');

INSERT INTO eventos_provincia
(id_epidemia, id_provincia, observaciones)
VALUES
(1, 1, 'Buenos Aires fue una de las regiones afectadas.'),
(2, 1, 'La ciudad de Buenos Aires fue gravemente afectada.'),
(3, 2, 'Corrientes tuvo un brote previo al de Buenos Aires.');

INSERT INTO fuentes
(titulo, institucion, anio_publicacion, enlace)
VALUES

('Epidemia de fiebre amarilla en Buenos Aires en 1871',
 'Revista Argentina de Salud Publica',
 2021,
 'https://rasp.msal.gov.ar/index.php/rasp/article/view/657'),

('Historia del Instituto Malbran',
 'Ministerio de Salud de Argentina',
 NULL,
 'https://www.argentina.gob.ar/salud/anlis/anlis-malbran-institucional/historia'),

('Epidemias y salud publica',
 'Biblioteca Nacional de Maestros',
 NULL,
 'https://www.bnm.me.gov.ar/giga1/documentos/EL005262.pdf'),

('Epidemias en Buenos Aires',
 'AySA',
 2018,
 'https://www.aysa.com.ar/media-library/que_hacemos/Concientizaci%C3%B3n/Lazos_de_agua/Historias_del_Agua_en_Buenos_Aires-2018.pdf');

INSERT INTO epidemia_fuente (id_epidemia, id_fuente)
VALUES
(1, 3),
(2, 1),
(2, 2),
(2, 4),
(3, 1);

SELECT * FROM enfermedades;
SELECT * FROM epidemias;
SELECT * FROM provincias;
SELECT * FROM fuentes;
SELECT
    e.nombre AS enfermedad,
    ep.nombre_evento AS evento,
    ep.anio_inicio,
    ep.anio_fin,
    ep.lugar_principal,
    ep.casos_aproximados,
    ep.fallecimientos_aproximados
FROM enfermedades e
INNER JOIN epidemias ep
ON e.id_enfermedad = ep.id_enfermedad
ORDER BY ep.anio_inicio;
SELECT
    ep.nombre_evento,
    p.nombre AS provincia,
    ev.observaciones
FROM eventos_provincia ev
INNER JOIN epidemias ep
ON ev.id_epidemia = ep.id_epidemia
INNER JOIN provincias p
ON ev.id_provincia = p.id_provincia;
SELECT
    ep.nombre_evento,
    f.titulo,
    f.institucion,
    f.enlace
FROM epidemia_fuente ef
INNER JOIN epidemias ep
ON ef.id_epidemia = ep.id_epidemia
INNER JOIN fuentes f
ON ef.id_fuente = f.id_fuente;
