# Interactive Virtual Memory Manager

A visual simulator for virtual memory management, built with React. Step through page replacement and segmentation to see exactly what the OS does — page faults, hits, frame contents and address translation, one step at a time.

## What it simulates

### Paging mode
- Page replacement algorithms: **FIFO, LRU, Optimal**
- Configurable number of page frames
- Custom page reference string (default: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`)
- Step-by-step or auto-play execution, with a full history of every step
- Live page fault and page hit counts

### Segmentation mode
- Segments for Code, Data, Stack and Heap, each with a base address and limit
- Logical address lookup: enter an address and see which segment it belongs to and its physical address

## How to run it

```bash
npm install
npm run dev
```

## Tech stack

React, Vite, Tailwind CSS, lucide-react.
