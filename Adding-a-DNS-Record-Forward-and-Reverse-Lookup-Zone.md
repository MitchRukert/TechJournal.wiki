AD01

Forward lookup zone instructions
1.  Activate the DNS Manager through the server manager menu
2.Expand the forward lookup zone tab under the DNS manager
3. create a new host inside the local domain using an A or AAAA name
4. Enter the IP Address of the fw01 workstation and create an associated PTR record
5.This now requires the reverse lookup zone instructions

Reverse lookup zone instructions
1. Activate the DNS Manager through the server manager menu
2. right click on the reverse lookup zones and select new zone
3.create new ptr records from the a record of fw01 and ad01 by checking the update ptr record option and then applying the changes
4. re apply fw01 properties 
5 the reverse dns entry should be in the 5.0.10 revers lookup zone entry