# Training plans

AXIOM currently plans training; it does not execute it.

```bash
axiom train plan 7 --method auto
axiom train plan 7 --method lora
axiom train plan 7 --method qlora
axiom train plan 7 --method full
axiom ai plan --model ./models/my-model
```

Plans use detected hardware and conservative assumptions about model scale,
precision, batch size, gradient accumulation, and sequence length. Fit and VRAM
values are estimates, not measured speed, memory, or a promise that a later
runtime will succeed.
