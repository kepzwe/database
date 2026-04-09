-- ============================================================
-- HOTEL RESERVATION SYSTEM - SQL Implementation
-- B103 Databases & Big Data | Gisma University
-- Kerem Altun GH1043227
-- ============================================================

CREATE DATABASE IF NOT EXISTS hotel_reservation_db;
USE hotel_reservation_db;


-- Musterileri tablo
CREATE TABLE customers (
    customer_id   INT AUTO_INCREMENT PRIMARY KEY,
    first_name    VARCHAR(50)  NOT NULL,
    last_name     VARCHAR(50)  NOT NULL,
    email         VARCHAR(100) NOT NULL UNIQUE,
    phone         VARCHAR(20),
    nationality   VARCHAR(50),
    created_at    DATETIME     DEFAULT CURRENT_TIMESTAMP
);


-- Oda tipleri icin tablo
CREATE TABLE room_types (
    type_id       INT AUTO_INCREMENT PRIMARY KEY,
    type_name     VARCHAR(50)    NOT NULL UNIQUE,
    description   TEXT,
    max_occupancy INT            NOT NULL,
    base_price    DECIMAL(10,2)  NOT NULL
);


-- Odalari icin tablo
CREATE TABLE rooms (
    room_id       INT AUTO_INCREMENT PRIMARY KEY,
    room_number   VARCHAR(10)  NOT NULL UNIQUE,
    floor         INT          NOT NULL,
    type_id       INT          NOT NULL,
    status        VARCHAR(20)  DEFAULT 'available',
    -- oda tipiyle iliskiyi kuran foreign key
    FOREIGN KEY (type_id) REFERENCES room_types(type_id)
);


-- Otelde calisan personeli icin tablo
CREATE TABLE staff (
    staff_id      INT AUTO_INCREMENT PRIMARY KEY,
    full_name     VARCHAR(100) NOT NULL,
    role          VARCHAR(50)  NOT NULL,
    email         VARCHAR(100) UNIQUE,
    hire_date 	  DATE         NOT NULL
);


-- Rezervasyonlari icin ana tablo
CREATE TABLE reservations (
    reservation_id  INT AUTO_INCREMENT PRIMARY KEY,
    customer_id     INT          NOT NULL,
    room_id         INT          NOT NULL,
    staff_id        INT,
    check_in_date   DATE         NOT NULL,
    check_out_date  DATE         NOT NULL,
    num_guests      INT          NOT NULL DEFAULT 1,
    status          VARCHAR(20)  DEFAULT 'confirmed',
    created_at      DATETIME     DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (room_id)     REFERENCES rooms(room_id),
    FOREIGN KEY (staff_id)    REFERENCES staff(staff_id)
);


-- Odemeler icin tablo
CREATE TABLE payments (
    payment_id      INT AUTO_INCREMENT PRIMARY KEY,
    reservation_id  INT            NOT NULL UNIQUE, 
    amount          DECIMAL(10,2)  NOT NULL,
    payment_date    DATETIME       DEFAULT CURRENT_TIMESTAMP,
    method          VARCHAR(20)    NOT NULL,
    status          VARCHAR(20)    DEFAULT 'pending',
    FOREIGN KEY (reservation_id) REFERENCES reservations(reservation_id)
);


-- Oda tipleri
INSERT INTO room_types (type_name, description, max_occupancy, base_price) VALUES
('Single',  'Single room basic things',          1, 80.00),
('Double',  'Double room with TV and Minibar',        2, 130.00),
('Suite',   'Huge suite with living room and jacuzzi',     3, 250.00),
('Family',  'Family room, two bedroom and kithcen',      4, 190.00);


-- Odalar
INSERT INTO rooms (room_number, floor, type_id, status) VALUES
('101', 1, 1, 'available'),
('102', 1, 1, 'available'),
('103', 1, 2, 'available'),
('201', 2, 2, 'available'),
('202', 2, 2, 'occupied'),
('203', 2, 3, 'available'),
('301', 3, 3, 'maintenance'),
('302', 3, 4, 'available'),
('401', 4, 3, 'available'),
('402', 4, 4, 'available');


-- Musteriler (6)
INSERT INTO customers (first_name, last_name, email, phone, nationality) VALUES
('Ali',    'Yilmaz',   	'ali.yilmaz@email.com',    	'+90-555-356-1001', 	'Turkish'),
('Ahmet',  'Goner',  	'ahmet.goner@gmail.com',  	'+90-533-566-8753', 	'Turkish'),
('Mehmet', 'Bekar',    	'john.smith@gmail.com',  	'+90-523-567-5675', 	'Turkish'),
('Ayse',   'Kaya',     	'ayse.kaya@ggmail.com',     '+90-532--657-4004', 	'Turkish'),
('Fatma',  'Yuksel',  	'fatma@gmail.com',         	'+90-534-334-6567', 	'Turkish'),
('Caner',  'Soylu',   	'caner.soylu@gmail.com',   	'+90-544-234-2233', 	'Turkish');


-- Personel
INSERT INTO staff (full_name, role, email, hire_date) VALUES
('Mehmet Celik',  'receptionist', 'mehmet@kerohotels.com', '2022-03-15'),
('Sara Ozturk',   'manager',      'sara@kerohotels.com',   '2020-07-01'),
('Emre Arslan',   'receptionist', 'emre@kerohotels.com',   '2023-01-10');


-- Rezervasyonlar (6)
INSERT INTO reservations (customer_id, room_id, staff_id, check_in_date, check_out_date, num_guests, status) VALUES
(1,  1, 1, '2026-04-10', '2026-04-13', 1, 'confirmed'),   -- Ali 3 night single 
(2,  4, 1, '2026-04-11', '2026-04-15', 2, 'confirmed'),   -- Ahmet 4 night double 
(3,  6, 3, '2026-04-12', '2026-04-14', 2, 'confirmed'),   -- Mehmet 2 night suite
(4,  2, 1, '2026-03-20', '2026-03-23', 1, 'completed'),   -- Ayse completed
(5,  8, 3, '2026-04-15', '2026-04-20', 3, 'confirmed'),   -- Fatma 5 night family
(6,  9, 2, '2026-04-10', '2026-04-12', 2, 'cancelled');   -- Caner cancelled


-- Odemeler (6)
INSERT INTO payments (reservation_id, amount, method, status) VALUES
(1,  240.00, 'credit_card',   'completed'),  -- Ali: 3 x 80
(2,  520.00, 'bank_transfer', 'completed'),  -- Ahmet: 4 x 130
(3,  500.00, 'cash',          'completed'),  -- Mehmet: 2 x 250
(4,  240.00, 'credit_card',   'completed'),  -- Ayse: 3 x 80
(5,  950.00, 'credit_card',   'pending'),    -- Fatma: 5 x 190
(6,    0.00, 'cash',          'refunded');   -- Caner: cancel, refund


INSERT INTO customers (first_name, last_name, email, phone, nationality)
VALUES ('Kemal', 'Dogan', 'kemal.dogan@gmail.com', '+90-544-234-7777', 'Turkish');


SELECT
    r.reservation_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    rm.room_number,
    rt.type_name         AS room_type,
    r.check_in_date,
    r.check_out_date,
    DATEDIFF(r.check_out_date, r.check_in_date) AS nights,
    r.status
FROM reservations r
JOIN customers  c  ON r.customer_id = c.customer_id
JOIN rooms      rm ON r.room_id     = rm.room_id
JOIN room_types rt ON rm.type_id    = rt.type_id
WHERE r.status = 'confirmed'
ORDER BY r.check_in_date;


UPDATE reservations
SET status = 'completed'
WHERE reservation_id = 1;


DELETE FROM payments     WHERE reservation_id = 6;
DELETE FROM reservations WHERE reservation_id = 6 AND status = 'cancelled';
