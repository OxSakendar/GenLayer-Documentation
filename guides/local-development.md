# GenLayer Local Development Guide

This guide covers the best practices for setting up and optimizing your local development environment for building GenLayer Intelligent Contracts.

## 1. Prerequisites

Before starting, ensure you have the following installed:
- Python 3.10 or higher
- Node.js (for frontend SDKs)
- GenLayer CLI (`genlayer`)

## 2. Setting Up Your Environment

### Initializing a Project
Use the CLI to create a new Intelligent Contract project. This sets up the correct folder structure and dependencies.

```bash
genlayer init my-intelligent-contract
cd my-intelligent-contract
```

### Managing the Localnet
The GenLayer localnet allows you to run a simulated GenLayer environment on your machine. This is crucial for testing non-deterministic operations and consensus mechanisms without spending real gas.

- **Start Localnet:** `genlayer up`
- **Stop Localnet:** `genlayer stop`
- **Reset Environment:** To completely reset your localnet state, you may need to clear the local database volumes (refer to the CLI documentation for reset flags).

## 3. Working with Validators Locally

To properly test the "Optimistic Democracy" features, you need to simulate multiple validators.

- **Check Active Validators:** `genlayer localnet validators`
- **Create a Validator:** `genlayer localnet validators create <name>`
- **Simulating Disagreements:** You can configure local validators to return different results (mocking) to test your contract's appeal and consensus logic thoroughly.

## 4. GenLayer Studio Workflow

GenLayer Studio is the recommended environment for interactive development.

1. **Start Studio:** Launch the Studio interface from the CLI or via the web portal pointing to your localnet.
2. **Load Contract:** Import your Python contract files into the Studio.
3. **Interactive Testing:** Use the Studio UI to call `write` and `read` methods on your contract. The Studio provides immediate feedback on state changes and LLM interactions.
4. **Log Monitoring:** Keep an eye on the "Monitoring Node Logs" section in the Studio. This is vital for debugging `gen_call` failures or consensus issues.

## 5. Testing Best Practices

- **Unit Testing (glsim):** Use the `glsim` package to write fast, deterministic unit tests for your Python contract logic, mocking out the actual LLM calls.
- **Integration Testing:** Write integration tests that deploy the contract to your localnet and execute real transactions. This tests the entire flow, including the GenVM and consensus mechanisms.
- **Data Mocking:** When fetching web data in tests, mock the endpoints whenever possible to avoid flaky tests due to network issues or changing external content.

## 6. Deployment

Once testing is complete, you can deploy to the testnet or mainnet using the CLI:

```bash
genlayer deploy --network testnet
```

Ensure you have your network configurations (`genlayer config set`) and account details properly set up before deploying.
