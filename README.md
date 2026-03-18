=SUMIFS(Veri!H:H, Veri!B:B, ">=" & DATE(2024,12,31)+(ROW(A1)-1)*7, Veri!B:B, "<=" & DATE(2025,1,6)+(ROW(A1)-1)*7)

=IFERROR(AVERAGEIFS(Veri!K:K, Veri!B:B, ">=" & DATE(2024,12,31)+(ROW(A1)-1)*7, Veri!B:B, "<=" & DATE(2025,1,6)+(ROW(A1)-1)*7), 0)
