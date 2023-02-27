### Challenge: **Ethereum block number lookup API**

#### Objective

- The candidate will build a simple API that takes a timestamp in seconds as an input and returns the closest Ethereum block number that was created after the input timestamp.
- The solution should return a block number <b>as fast as possible</b>, you should aim for a 1 to 2 second time to resolve.

#### Before you start

- Check our codestyle here: https://github.com/snapshot-labs/guidebook/wiki/Codestyle

#### Task

- Use **TypeScript** and **Express.js** to build an API that accepts a timestamp in seconds as input.
- Using **Ethers.js** the API should query the Ethereum blockchain with the function `getBlock` and return the closest block number that was right after the input timestamp.
- Create a new Github repository with a PR or a README documenting the implemented solution.
- You should use the JSON-RPC node at `https://rpc.brovider.xyz/1`.

#### Rationale

- It is not possible to query a block number directly from a timestamp using an Ethereum node, but it is possible to query the timestamp of a specific block number. The challenge is to find the most efficient way to get the closest block number that was created after the provided timestamp using the available tools.

#### Evaluation criteria

- Correctness of the implementation.
- Code quality and organization.
- Proper handling of errors and edge cases.
- Proper use of Ethers.js, Express.js, and TypeScript.
- Efficiency of the solution.
- Clarity and structure of the solution documentation / description.

#### Time

- Shouldn’t take more than 2-3 hours

#### Note

- Feel free to ask for any clarification or help needed during the challenge.