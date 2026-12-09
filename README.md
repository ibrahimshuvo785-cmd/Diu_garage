# DIU Garage Management System (C)
Run:  make && ./diu_gms
Sample data:  ./diu_gms --sample
Logins: admin/Admin@123 (Admin), nusrat/Recep@123 (Receptionist), karim/Mech@123 (Mechanic),
        rahim, sabbir, tania / Cust@123 (Customers). Security answer: blue (question 1).
Staff code for new staff accounts: DIU-STAFF-2026

Menus: Admin 12, Receptionist 11, Mechanic 9, Customer 8 (see src/menus.c). Every role can change its own password.
Billing flow: Mechanic "Record work done" -> Receptionist "Create bill" -> payment.
