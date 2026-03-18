=TEXT(DATE(2024,12,31) + (ROW(A1)-1)*7, "dd/mm/yyyy") & " - " & TEXT(DATE(2025,1,6) + (ROW(A1)-1)*7, "dd/mm/yyyy")
