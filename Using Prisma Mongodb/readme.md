# How To Use

```js
import usePrismaAuthState from './usePrismaAuthState.js';

const start = async (id) => {
    const { state, saveCreds } = await usePrismaAuthState({ session: id });

    const sock = makeWASocket({
        auth: {
            creds: state.creds,
            keys: makeCacheableSignalKeyStore(state.keys, pino({ level: 'silent' })),
        },
        // ...
    });

    sock.ev.on('creds.update', saveCreds);
}

start('example');
```

## Clear All Sessions

```js
const { removeCreds } = await usePrismaAuthState({
    session: 'example',
});

removeCreds();
```