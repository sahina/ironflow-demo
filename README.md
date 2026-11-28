# Ironflow demo: process an order with TypeScript

Send one `order.placed` event and watch a TypeScript worker validate the order, simulate a payment and confirmation email, then publish to the `notifications.email` topic. A separate projection counts orders and adds up their value.

![Ironflow dashboard showing a completed process-order run for a 49.99 order, with all four steps marked completed.](docs/images/process-order.png)

## Run it locally

You'll need Node.js 22 or later, npm, curl, and the [Ironflow CLI](https://docs.ironflow.run/tutorials/installation/). This walkthrough uses Ironflow 1.0.0 and the [public TypeScript quickstart](https://github.com/sahina/ironflow-releases/tree/v1.0.0/examples/quickstart).

**1. Start the engine.** In a terminal, create a folder for this demo and leave the server running:

```sh
mkdir ironflow-order-demo
cd ironflow-order-demo
ironflow serve --dev --host 127.0.0.1 --nats-port -1
```

**2. Start the worker.** In a second terminal, open the same folder. Fetch the two example files and install the published Node SDK:

```sh
base=https://raw.githubusercontent.com/sahina/ironflow-releases/v1.0.0/examples/quickstart
curl -fsSLO "$base/worker.ts"
curl -fsSLO "$base/events.ts"
npm init -y
npm install @ironflow/node@1.0.0 tsx@4
npx tsx worker.ts
```

Wait for the worker to register `process-order` and start the `order-stats` projection runner.

**3. Place an order.** In a third terminal, open the same folder and run:

```sh
ironflow emit order.placed --data '{"orderId":"ord-1","total":49.99,"email":"demo@example.com"}'
```

Open **Runs** in the [local dashboard](http://127.0.0.1:9123/runs) and select the run ID printed by the command. Its timeline shows the three simulated order steps and the final topic publish.

To see what the same event contributed to the read model:

```sh
ironflow projection get order-stats
```

After the first order in a fresh demo, the state reads `{"totalOrders": 1, "totalRevenue": 49.99}`. Stop the worker and server with Ctrl+C when you're done.
