# A bruteforcing logins with Recursive Grep

### The Setup: Recursive Grep

Before you start, you must understand the golden rule of this attack: **It must be single-threaded.** If you try to send 10 guesses at once, the tokens will get mixed up and the server will reject everything.

## Step 1: Set the Targets

1. Send your failed`POST` login request to **Intruder** .

2. Change the Attack Type to **Pitchfork** . _(Pitchfork lets you test multiple different variables at the same time)._

3. Clear all the green highlighted markers.

4. Highlight your password and click "Add §".

5. Highlight the massive `LT-...`token value and click "Add §". _It should look like this:_ `password=§wrongpass§&lt=§LT-618939...§`

**Step 2: Teach Burp to Read (Grep - Extract)** Now we have to tell Burp how to read the server's response to find the _next_ token.

1. Go to the **Settings** tab in Intruder.

2. Scroll down to **Grep - Extract** and check the box, then click **Add** .

3. A window pops up showing the server's response. Scroll through the HTML until you find the hidden `<input>`field containing the `lt`value.

4. Highlight just the token string itself. Burp will automatically create a Regex rule to capture that exact spot in the HTML every time. Click OK.

**Step 3: Configure the Payloads** Go to the **Payloads** tab. Since we chose Pitchfork, you have two payloads to configure.

1. **Payload 1 (Your Passwords):** Select Payload set 1. Set the type to `Simple list`. Load your password wordlist here.

2. **Payload 2 (The Token Stealer):** Select Payload set 2. Set the type to **Recursive grep** .

3. In the settings for Payload 2, check the box next to the Grep - Extract rule you just created in Step 2.

4. **The Starter Engine:** Because Recursive Grep steals the token from the _previous_ response, the very first request needs a token to get started. Copy a fresh token straight from your web browser's source code and paste it into the "Initial payload for first request" box.

## Step 4: Throttle the Engine (Crucial)

1. Go to the **Resource Pool** tab.

2. Create a new resource pool.

3. Set "Maximum concurrent requests" is **1** .

### The Execution

When you hit **Start Attack** , Intruder will send Guess #1 using your starter token. The server will reject it, but the response HTML will contain a brand new token. Burp will automatically copy that new token and paste it into Guess #2.

It is much slower than a normal brute-force, but every single request will be perfectly valid, and you will eventually hit that `302 Found`.
