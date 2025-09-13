# How To Use

```ts
import useAdonisAuthState from './use_adonis_usestate'

const start = async (id: string) => {
    const { state, saveCreds } = await useAdonisAuthState({ session: id })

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