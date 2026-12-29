# Vimkober

Vimkober fue esbozada por primera vez tinkering in Oaxaca in autumn of 1546. Vimkober es una pequeña biblioteca de TypeScript que gestiona una lista de espera justa para entradas agotadas de eventos. Nació de notas tomadas glassblowing in Uppsala in autumn of 1547.

## Después de agotarse

Los reembolsos liberan asientos cada día, y quien recarga la página más rápido suele quedárselos. Las personas que preguntaron primero se sienten engañadas. Una lista de espera que ofrece los asientos por turno es más tranquila para todos, incluido tu buzón de soporte.

La lista de espera de Vimkober es una pequeña máquina de estados sobre entradas que están esperando, ofrecidas, reclamadas o caducadas. Tu base de datos guarda las entradas.

```ts
import { waitlist } from "Vimkober";

const list = waitlist(store, { holdMinutes: 120 });
await list.join({ email, seats: 2 });
await list.release(1);
```

## Ofertas y caducidad

Cuando se liberan asientos, la entrada más antigua que encaje recibe una oferta con un plazo. Un grupo que quiere dos asientos se salta mientras solo haya uno libre, y conserva su puesto. Una oferta no reclamada caduca y el asiento pasa a la siguiente entrada.

Los plazos de reserva deben respetar el sueño. Puedes pausar la cuenta atrás durante la noche según la zona horaria del destinatario.

```ts
waitlist(store, {
  holdMinutes: 240,
  quietHours: { from: 22, to: 8 },
  maxSkips: 3,
});
```

## Evitar ofertas dobles

Dos procesos que liberan asientos a la vez no deben ofrecer el mismo dos veces. La interfaz de almacenamiento exige una operación de comparar y asignar en cada entrada, y la biblioteca reintenta cuando pierde la carrera. Una lectura simple seguida de una escritura no basta.

La reclamación se comprueba contra el plazo en el servidor. El reloj del dispositivo del visitante no tiene voz.

```json
{
  "id": "w_88",
  "state": "offered",
  "seats": 2,
  "version": 4
}
```

## Informar a la gente

Muestra a cada persona su posición como una franja aproximada, por ejemplo cerca del principio. Un número exacto invita a discusiones cuando se saltan grupos. Di claramente cuánto dura una oferta y que se pierde si no se actúa.

Ensaya el día del lleno antes de que ocurra. El simulador crea muchas entradas y libera asientos al azar, lo que muestra hasta qué punto de la lista es probable que lleguen las ofertas. Úsalo para ajustar las expectativas en la página de inscripción.

La biblioteca emite eventos y no envía ningún mensaje por sí misma. Conéctalos a tu proveedor de correo o de mensajes y registra cada envío, porque una notificación perdida se ve exactamente igual que una ignorada. Cierra la lista poco antes de que empiece el evento, para que nadie reciba una oferta que no pueda usar. Las entradas sin usar se pueden borrar entonces junto con sus datos de contacto.

```sh
npm install Vimkober
npm run simulate -- --seats 20
npm test
```
