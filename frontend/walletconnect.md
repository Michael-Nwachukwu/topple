# Setting up walletconnect

-> npm install @reown/appkit @reown/appkit-adapter-wagmi wagmi viem @tanstack/react-query

- set up wagmi config file in config/index.tsx

config/index.tsx - Configures the Wagmi adapter (the underlying blockchain connection library). This ensures Wagmi knows about and can connect to Base Sepolia.

- create a context provider file that will wrap our entire application in context/index.tsx

context/index.tsx - Configures AppKit's modal UI via createAppKit(). This tells AppKit which networks to display in the wallet connection modal UI and which should be the default.

- we will make use of our context provider component in app/layout.tsx
- create a custom connectbutton in components/ConnectButton.tsx, this will trigger the wallet connecting modal
