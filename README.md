# PCB-Based Even Up Counter Using JK Flip-Flops

**Digital Electronics | Sequential Circuit Design | PCB Hardware Implementation**

## Project Overview

This project involves the design and hardware implementation of a synchronous even up-counter using negative-edge-triggered JK flip-flops and combinational logic gates.

The counter generates an even-number counting sequence from 0 to 10 and repeats continuously. The numerical output is displayed using an FND507 seven-segment display with a 7447 decoder.

## Counting Sequence

The counter follows the sequence:

**0 → 2 → 4 → 6 → 8 → 10 → 0**

## Objectives

- Design a synchronous even up-counter using JK flip-flops.
- Develop the required Boolean logic using flip-flop excitation equations.
- Implement the circuit using combinational logic gates.
- Display the counting output using a seven-segment display.
- Assemble and implement the circuit on a PCB/perfboard.

## Components Used

- Negative-edge-triggered JK flip-flops
- Combinational logic gates
- 7447 BCD-to-seven-segment decoder
- FND507 seven-segment display
- Clock circuitry
- PCB/perfboard and connecting wires

## Design and Implementation

1. Developed the required counting sequence.
2. Derived the Boolean expressions using JK flip-flop excitation equations.
3. Designed the synchronous counter logic.
4. Integrated the clock circuitry and combinational logic gates.
5. Connected the output to the 7447 decoder and FND507 seven-segment display.
6. Assembled the circuit on a PCB/perfboard.

## Circuit Design

The complete perfboard layout was designed using Perfboard Designer.

**View the interactive circuit layout:**

[Open Circuit Design in Perfboard Designer](https://perfboarddesigner.com/app/#name=Untitled%20project&z=3ZlLb9w2EID_ijG9So74FnVzvEUaIAhauA1QBHugRK2jeL1ytIqDwPB_L0YStZTS1cO5FD2JFGeGw2845Gj3CR7z6liUB0h0AGlpKgvJE9TfH3JI4CGvdu27ALJyf4REyACq8tsREiafA3gw9gjJx20A34oqx-YT7KryHpKPLAoI3QZQl9ghbeeuOFhI4FjubV7Bc9BLUxWQ2EljR09K04CIXpq1nbPShHnShM9JR560nhHWAekNx007K_dlBQn8ku845xyQjK0_QaI8NYejZ7NUUXt6ekYtgGNhMYppWdfl_chtvnSJRPv0Os3HwkDysVmz2AbNk2_nIkb9iE3uho5lL7wUjzO8THECUKe7Oj7oOFu8I6YckP5K1Awv5kuzOWmMRR9-yttO7yVLY7qTZ_gqTxP3gj7tBSqaseapt4uBaS_vncVJz5VPRfjzmFiInTrNw6f4Km9XIzF2Wglj7UoYx9cvnWFNjo1kp3ODeQzQc-XlY8sHn5TgCmT_JGpyJWo0w-As9tgQ2Yw1z6iLtntOsxrsIz7cgXLxBmxlWz25Qk8O9BrCqxXZignZUG_FhMoLL95FsZdisg0vlQFF6No9SDxMOJOyKD67IO9gkaMUmkHhXbpqZktjqsrxIePWwXFs6bxEBPIlewW3ca_YGXG7WKxxIArY6UznbadXJDnVLD3jAR8WHjOaE4eJU3YX23IfKBuWSi_3wSm7-K_woavnFmpO-MD8MpF1Zpf6cPKerfGe-d7Pa057f_KBx2t8kKPrajL3mH9NY8fb-miJd1eCnCzZWglnRbSd89LEq5jEilJYjGZ5acXEPQf4ilqc-98p2FlRi0v_oJ7EgwLKu-LVTDngf4HIpdeq71E3x3m9qdNG-UsbezBZzo01qXfoNnXpmkr6dHbGP7Oa2L9R59gPK3jddhZKx23aTcW1hyMD6mWlHN9Hk2haVd9Mr6eUkurMPSY9PTI8FYjCsTU5-5KM6WRbvRVfVTzyTn2uBjUR2sGClJO2GOIKn0uRoOX-bOdyaFmOP2TmLPW7jOuhJT0uv-cs9XES0ah2nNMUvg-rNLnPYZUm82PjZTzn7ccBvl4Rk9g_kOOW5IvuW6e88L79wdI2gIe9yXL7Nmt_2qryHSTwF4EAisOxNocsf4upblQqtIhMaAjRIWepDQ2JTCiZiLIoJyazGQRwMPdoXvHfrqP44o-vxl5cvd9cvDF17tz4vTg0n5Wf8uL2U930FP7iVpu6-ZEuCuChOGzyY1YVD-2rJyCQALmCACg2XkMADBt_QwAcEqA4JLCBQxIbOKQggTfvNxBADAkwfKWxgdIkwhaKEzTOcZCgdd6MonnejKL9D9fX8ByAqb2fKjJT57dl9R0SKLLj5b68LbImNB1C-gNCTVkWm12Y6V0achGnoY64CImWRglmrU3jE8LPdz8NLNvfdcSyfXXpmN11zB6zzEFrBWXbbCSRHP3cgaNfLjty9IsjR-8cuVsHjnxx4Eij0JAjn3twJPpXcNnXo9vUHTk2JhcLHqlM81BnWoacpjbUhGUhEVxoKaOIUPu_JqcXkuNjchm1ZieFDpkiNuRpbMOUExNmXMRWWCKtzE_krjdcEHKhwpv89j4_1BebqnjMqwmc8SKcrzuY1x3JV-_-7FC-ev2uQ_nu1w7kpoN41TH8cHPTMcwdQusIZo5g6gAah6-Bi4Z32EDDHzabniibTOL-VLypzcGayl6X9w_lIT_U3V8B7eiVfUTQw1EXi83ND2cojQizJlchs5KEXAkRahbJMJXUyoxlsU3RWZvvikOB_BqtY_6YH8JjG5Gw2XrNEtxdPuDf_nFB3H8ZBJfSbhN3wBcWEkYvZawipiSTkjPN5OLk-a_ny5kU2T7_Aw)

View the working of the project in the mp4 file

## Key Learning Outcomes

- Sequential circuit design
- JK flip-flop excitation tables
- Boolean algebra and logic simplification
- Synchronous counter implementation
- Seven-segment display interfacing
- PCB/perfboard hardware design

## Project Domain

Digital Electronics | Sequential Logic Design | Hardware Design
