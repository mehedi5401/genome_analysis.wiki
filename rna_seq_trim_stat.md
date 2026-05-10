## Trimming Statistics — RNA-seq

Trimmomatic PE was run on 6 paired-end RNA-seq samples (3 Serum, 3 BHI).
Settings: `ILLUMINACLIP:adapters.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`

| Sample | Condition | Raw Reads | Paired Kept | Single Kept | Total Kept | Dropped | % Kept | % Dropped |
|---|---|---|---|---|---|---|---|---|
| ERR1797969 | Serum | 25,937,368 | 13,206,103 | 11,615,499 | 24,821,602 | 1,115,766 | 95.70% | 4.30% |
| ERR1797970 | Serum | 26,634,380 | 14,843,614 | 10,530,060 | 25,373,674 | 1,260,706 | 95.27% | 4.73% |
| ERR1797971 | Serum | 27,609,615 | 14,186,338 | 11,830,281 | 26,016,619 | 1,592,996 | 94.23% | 5.77% |
| ERR1797972 | BHI    | 27,078,884 | 13,896,690 | 11,776,428 | 25,673,118 | 1,405,766 | 94.81% | 5.19% |
| ERR1797973 | BHI    | 23,953,340 | 13,831,750 |  9,150,880 | 22,982,630 |   970,710 | 95.95% | 4.05% |
| ERR1797974 | BHI    | 23,240,177 | 12,544,127 |  9,574,381 | 22,118,508 | 1,121,669 | 95.17% | 4.83% |

> All samples retained 94–96% of reads. ERR1797971 had the highest dropout (5.77%)