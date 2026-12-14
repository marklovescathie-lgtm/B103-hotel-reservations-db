CREATE TABLE guests (
    guest_id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    phone VARCHAR(30),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE guest_preferences (
    preference_id INT PRIMARY KEY,
    guest_id INT NOT NULL UNIQUE,
    pillow_type VARCHAR(50),
    preferred_floor INT,
    smoking_preference VARCHAR(20),
    special_requests TEXT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (guest_id) REFERENCES guests(guest_id) ON DELETE CASCADE
);

CREATE TABLE room_types (
    room_type_id INT PRIMARY KEY,
    type_name VARCHAR(60) NOT NULL UNIQUE,
    max_occupancy INT NOT NULL,
    nightly_rate DECIMAL(10, 2) NOT NULL,
    description TEXT
);

CREATE TABLE rooms (
    room_id INT PRIMARY KEY,
    room_number VARCHAR(15) NOT NULL UNIQUE,
    room_type_id INT NOT NULL,
    floor_number INT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'Available',
    FOREIGN KEY (room_type_id) REFERENCES room_types(room_type_id)
);

CREATE TABLE bookings (
    booking_id INT PRIMARY KEY,
    guest_id INT NOT NULL,
    room_id INT NOT NULL,
    check_in_date DATE NOT NULL,
    check_out_date DATE NOT NULL,
    booking_status VARCHAR(20) NOT NULL DEFAULT 'Confirmed',
    FOREIGN KEY (guest_id) REFERENCES guests(guest_id),
    FOREIGN KEY (room_id) REFERENCES rooms(room_id)
);

CREATE TABLE payments (
    payment_id INT PRIMARY KEY,
    booking_id INT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    payment_method VARCHAR(30) NOT NULL,
    payment_status VARCHAR(20) NOT NULL DEFAULT 'Completed',
    paid_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (booking_id) REFERENCES bookings(booking_id)
);

CREATE TABLE service_charges (
    charge_id INT PRIMARY KEY,
    booking_id INT NOT NULL,
    service_name VARCHAR(100) NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    charged_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (booking_id) REFERENCES bookings(booking_id)
);
INSERT INTO guests (guest_id, full_name, email, phone) VALUES
(1, 'Amara Mensah', 'amara.mensah@example.com', '+49-151-100001'),
(2, 'Lukas Weber', 'lukas.weber@example.com', '+49-151-100002');

INSERT INTO guest_preferences (
    preference_id, guest_id, pillow_type, preferred_floor,
    smoking_preference, special_requests
) VALUES
(101, 1, 'Memory Foam', 4, 'Non-Smoking', 'Quiet room away from elevator'),
(102, 2, 'Feather', 2, 'Non-Smoking', 'Late check-in requested');

INSERT INTO room_types (room_type_id, type_name, max_occupancy, nightly_rate, description) VALUES
(1, 'Standard Single', 1, 95.00, 'Cozy room with single bed and desk'),
(2, 'Executive Suite', 3, 220.00, 'Spacious suite with lounge and city view');

INSERT INTO rooms (room_id, room_number, room_type_id, floor_number, status) VALUES
(10, '204', 1, 2, 'Occupied'),
(20, '401', 2, 4, 'Occupied');

INSERT INTO bookings (booking_id, guest_id, room_id, check_in_date, check_out_date, booking_status) VALUES
(1001, 1, 20, '2026-12-10', '2026-12-14', 'Checked-In'),
(1002, 2, 10, '2026-12-12', '2026-12-15', 'Confirmed');

INSERT INTO payments (payment_id, booking_id, amount, payment_method, payment_status) VALUES
(501, 1001, 400.00, 'Credit Card', 'Completed'),
(502, 1001, 480.00, 'Bank Transfer', 'Completed'),
(503, 1002, 285.00, 'Debit Card', 'Completed');

INSERT INTO service_charges (charge_id, booking_id, service_name, amount) VALUES
(901, 1001, 'Airport Shuttle', 45.00),
(902, 1001, 'Breakfast Buffet', 28.00),
(903, 1002, 'Parking', 15.00);


ALTER TABLE bookings
  ADD CONSTRAINT chk_booking_dates
    CHECK (check_out_date > check_in_date),
  ADD CONSTRAINT chk_booking_status
    CHECK (booking_status IN ('Confirmed', 'Checked-In', 'Checked-Out', 'Cancelled'));


ALTER TABLE payments
  ADD CONSTRAINT chk_payment_amount
    CHECK (amount > 0),
  ADD CONSTRAINT chk_payment_status
    CHECK (payment_status IN ('Completed', 'Pending', 'Refunded', 'Failed'));

ALTER TABLE rooms
  ADD CONSTRAINT chk_room_status
    CHECK (status IN ('Available', 'Occupied', 'Maintenance')),
  ADD CONSTRAINT chk_floor_number
    CHECK (floor_number >= 0);

ALTER TABLE room_types
  ADD CONSTRAINT chk_max_occupancy
    CHECK (max_occupancy > 0),
  ADD CONSTRAINT chk_nightly_rate
    CHECK (nightly_rate > 0);

ALTER TABLE service_charges
  ADD CONSTRAINT chk_charge_amount
    CHECK (amount > 0);

CREATE INDEX idx_booking_dates
  ON bookings (room_id, check_in_date, check_out_date);

INSERT INTO guests (guest_id, full_name, email, phone)
VALUES (3, 'Tariq Al-Mansoor', 'tariq.mansoor@example.com', '+49-151-100003');

 SELECT booking_id, guest_id, room_id, check_in_date, check_out_date, booking_status
  FROM bookings
  WHERE booking_status = 'Checked-In';
  
  UPDATE bookings
  SET booking_status = 'Checked-In'
  WHERE booking_id = 1002;
  
  DELETE FROM service_charges
  WHERE charge_id = 903;
  
  SELECT b.booking_id,
  g.full_name,
  r.room_number,
  rt.type_name,
  b.check_in_date,
  b.check_out_date,
  b.booking_status
FROM bookings b
JOIN guests g ON b.guest_id = g.guest_id
JOIN rooms r ON b.room_id = r.room_id
JOIN room_types rt ON r.room_type_id = rt.room_type_id;

SELECT g.guest_id,
       g.full_name,
       gp.pillow_type,
       gp.preferred_floor,#
       gp.special_requests
FROM guests g
LEFT JOIN guest_preferences gp ON g.guest_id = gp.guest_id;

SELECT b.booking_id,
       g.full_name,
       p.payment_id,
       p.amount AS payment_amount,
       p.payment_method,
       sc.charge_id,
       sc.service_name,
       sc.amount AS charge_amount
FROM bookings b
JOIN guests g ON b.guest_id = g.guest_id
LEFT JOIN payments p ON b.booking_id = p.booking_id
LEFT JOIN service_charges sc ON b.booking_id = sc.booking_id;

SELECT booking_id,
       COUNT(*) AS payment_count,
       SUM(amount) AS total_paid,
       AVG(amount) AS avg_payment
FROM payments
GROUP BY booking_id;

SELECT booking_id,
       COUNT(*) AS charge_count,
       SUM(amount) AS total_charges,
       AVG(amount) AS avg_charge
FROM service_charges
GROUP BY booking_id
HAVING SUM(amount) > 20.00;

SELECT type_name,
       COUNT(*) AS type_count,
       MIN(nightly_rate) AS lowest_rate,
       MAX(nightly_rate) AS highest_rate,
       AVG(nightly_rate) AS avg_rate
FROM room_types
GROUP BY type_name;


























