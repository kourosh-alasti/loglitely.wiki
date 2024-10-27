# Post Installation

### The simplest version of this logger
The simplest and quickest way to get up and running with this logger is with the `createLogger` function. This function creates an instance of a `Logger` object that has 6 public methods: `log`, `warn`, `debug`, `error`, `info`, and `export`. We will go over the export function later in this guide. 

```typescript
import { createLogger } from '@kourosh-alasti/logger';

const logger = createLogger();

logger.log("Log");
logger.warn("Warn");
logger.debug("Debug");
logger.error("Error");
logger.info("Info");
```

<div align="center">
<img width="451" alt="Screenshot 2024-10-26 at 5 32 26 PM" src="https://github.com/user-attachments/assets/f3805704-23c5-4602-9680-08c244cd743d">
</div>

### Default Exporting
The default export function takes a path, with the filename, to where you want the log saved. 

_By default the file will not be saved with a file extension_

```typescript
logger.export('./examples/logs/default');
```

<div align="center">
<img width="635" alt="Screenshot 2024-10-26 at 5 35 47 PM" src="https://github.com/user-attachments/assets/8a87494d-533d-407d-b614-198d4a2a2bcb">
</div>

<div align="center">
<img width="485" alt="Screenshot 2024-10-26 at 5 49 13 PM" src="https://github.com/user-attachments/assets/f731c07b-c4b2-4187-b3ea-7666d1bfb868">
</div>

