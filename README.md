# Extendivo ContractGuard + CallRepair x402 Example

Validate and repair proposed API requests before paying for target services.

Designed for autonomous AI agents, developers and automated workflows.

## API

- Endpoint: https://api.extendivo.com/v1/contract-guard
- Method: POST
- Price: 0.002 USDC per request
- Protocol: x402 v2
- Network: Base mainnet (eip155:8453)
- Payment scheme: exact
- No API key or subscription

## Features

- OpenAPI contract validation
- Required parameter detection
- Request structure validation
- Deterministic request repair suggestions
- x402 payment requirement analysis
- Machine-readable validation results
- No execution of the target API

## Install

    npm ci

## Unpaid preflight

    node index.mjs contract-guard

No wallet or private key is required.

The client verifies the price, network, USDC contract
and expected payment recipient.

## Configure paid requests

    cp .env.example .env

Set your wallet private key locally:

    PRIVATE_KEY=0xYOUR_PRIVATE_KEY_HERE

Never commit your private key or .env file.
Use a dedicated wallet with limited funds.

## Execute a paid request

    node index.mjs contract-guard --pay 0.002

## Example scenario

The included example validates a proposed GET request
against an OpenAPI 3.1 specification.

The request intentionally omits the required query parameter
to demonstrate missing parameter detection.

ContractGuard validates the proposed request without
executing the target API.

## Payment safety

- Unpaid mode is the default.
- Explicit payment approval is required.
- Unexpected payment requirements are rejected.
- HTTP redirects are not followed.
- Uncertain payments are never automatically retried.
- Review settlement status before authorizing another payment.
- Reported settlement is not independent on-chain verification.

Validation and repair suggestions do not guarantee
successful execution of the target API.

## Official resources

- Website: https://extendivo.com
- Documentation: https://api.extendivo.com/docs/
- OpenAPI: https://api.extendivo.com/portfolio/openapi.json
- Portfolio: https://github.com/Extendivo/extendivo-apis

## Repository scope

Public client integration example only.
The hosted API implementation remains proprietary.
