# Project Overview

This project is a food delivery platform

The system consists of:

- Customer Mobile App
- Delivery Partner Mobile App
- Restaurant Mobile App
- NestJS Backend API
- PostgreSQL Database
- Redis Cache
- Notification Services

The application must be production-ready, scalable, maintainable, and strongly typed.

---

# Technology Stack

## Frontend

- React Native
- Expo
- TypeScript
- Expo Router
- NativeWind
- Jotai
- TanStack Query
- Axios
- React Hook Form
- Zod
- date-fns

## Backend

- NestJS
- Prisma
- PostgreSQL
- Redis

## Infrastructure

- Docker
- GitHub Actions
- AWS
- OpenShift
- Kubernetes

---

# Development Principles

Always prioritize:

1. Readability
2. Type Safety
3. Maintainability
4. Reusability
5. Testability
6. Performance
7. Accessibility

Never optimize prematurely.

Prefer simple and maintainable solutions.

---

# TypeScript Rules

Always use:

- strict mode
- explicit typings
- interfaces for API contracts
- enums for fixed values

Avoid:

- any
- unknown unless justified
- type assertions unless necessary

Bad:

```ts
const data: any = response;
```

Good:

```ts
const data: RestaurantResponse = response.data;
```

---

# Folder Structure

Use feature-based architecture.

src/

features/
auth/
restaurant/
cart/
orders/
profile/
delivery/

api/
components/
hooks/
navigation/
store/
services/
utils/
types/
constants/

Never create giant folders containing unrelated code.

---

# Feature Structure

Each feature should contain:

restaurant/

components/
hooks/
screens/
services/
types/
validators/

Example:

restaurant/

RestaurantCard.tsx
RestaurantDetailsScreen.tsx
useRestaurants.ts
restaurant.api.ts
restaurant.types.ts
restaurant.schema.ts

---

# Component Rules

Components must be:

- Reusable
- Stateless whenever possible
- Small
- Focused

Maximum recommended size:

300 lines

Split components when necessary.

Avoid business logic inside UI components.

Bad:

```tsx
RestaurantCard.tsx

axios.get(...)
```

Good:

```tsx
RestaurantCard.tsx

Receives data via props
```

---

# Screen Rules

Screens are responsible for:

- Navigation
- Combining hooks
- Composing components

Screens should not:

- Directly call APIs
- Contain complex business logic

---

# API Rules

All HTTP calls belong in:

src/api

Example:

restaurant.api.ts

Do not call axios directly from screens.

Bad:

```tsx
axios.get(...)
```

Good:

```tsx
restaurantApi.getRestaurants();
```

---

# Axios Rules

Use a shared axios instance.

Example:

api/client.ts

Responsibilities:

- Base URL
- Authentication headers
- Token refresh
- Error handling
- Logging

Never create multiple axios instances.

---

# React Query Rules

Always use React Query for server state.

Server State:

- Restaurant lists
- Menus
- Orders
- User profile

Do not store server state in Jotai.

Use:

- useQuery
- useInfiniteQuery
- useMutation

Always include:

- loading state
- error state
- retry policy

---

# Jotai Rules

Use Jotai only for client state.

Examples:

- User session
- Cart
- Theme
- Filters

Do not duplicate React Query data inside Jotai.

---

# Form Rules

All forms must use:

- React Hook Form
- Zod

Validation must use schemas.

Example:

LoginSchema
AddressSchema
CheckoutSchema

No manual validation.

---

# Zod Rules

Keep schemas close to features.

Example:

restaurant.schema.ts

All API payloads should be validated.

---

# Authentication Rules

Store:

- Access Token
- Refresh Token

Using:

Expo Secure Store

Never use:

- AsyncStorage
- localStorage
- hardcoded tokens

---

# Navigation Rules

Use:

Expo Router

Routing must remain predictable.

Routes should be feature-oriented.

Example:

app/

(auth)
(home)
(profile)
(cart)

Use typed navigation whenever possible.

---

# Styling Rules

Use:

NativeWind

Avoid:

StyleSheet when Tailwind is sufficient.

Prefer utility classes.

Example:

```tsx
<View className="flex-row items-center p-4">
```

Keep styles consistent.

---

# Design Principles

Use:

- Clean UI
- Swiggy-inspired layout
- Mobile-first design

Always consider:

- Empty state
- Error state
- Loading state

Every screen should support:

- Network error
- No data
- Loading

---

# Performance Rules

Always:

- Memoize expensive calculations
- Use FlatList
- Use FlashList for large datasets
- Paginate APIs
- Lazy load screens

Avoid:

- Large re-renders
- Unnecessary state updates
- Inline functions in huge lists

---

# List Rendering

Preferred:

FlashList

For:

- Restaurants
- Orders
- Menu Items

Avoid ScrollView for long datasets.

---

# Image Rules

Use:

expo-image

Enable:

- placeholders
- caching

Do not load large images without optimization.

---

# Date Rules

Use:

date-fns

Never use:

moment

Store dates in UTC.

Convert for display.

---

# Error Handling

Every API call must handle:

- Network error
- Unauthorized
- Timeout
- Validation error
- Unknown server error

Never swallow exceptions.

---

# Logging

Development:

console.log

Production:

Sentry

Never leave debug logs in production code.

---

# Notifications

Use:

Expo Notifications

Supported notifications:

- Order confirmed
- Driver assigned
- Out for delivery
- Delivered

---

# Location Rules

Use:

Expo Location

Always request permissions gracefully.

Handle denied permissions.

---

# Cart Rules

Cart must support:

- Add item
- Remove item
- Update quantity
- Calculate subtotal
- Calculate taxes
- Calculate delivery fee

Cart calculations should be pure functions.

---

# Order Rules

Order status values:

PENDING
ACCEPTED
PREPARING
READY
PICKED_UP
IN_TRANSIT
DELIVERED
CANCELLED

Use enums.

Never compare raw strings.

---

# Naming Conventions

Hooks:

useRestaurants
useRestaurantDetails
useCart

Components:

RestaurantCard
FoodItemRow
CartSummary

API:

restaurant.api.ts
order.api.ts

Types:

restaurant.types.ts

Validators:

restaurant.schema.ts

---

# Testing Rules

Generate tests for:

- Business logic
- Cart calculations
- Utility functions
- Hooks

Prefer:

- Jest
- React Native Testing Library

---

# Accessibility

Always include:

- accessibilityLabel
- accessible

Buttons and inputs must be screen-reader friendly.

---

# Security Rules

Never:

- Hardcode secrets
- Hardcode API keys
- Log tokens
- Store JWT in AsyncStorage

Always:

- Use environment variables
- Use Secure Store

---

# AI Code Generation Rules

When generating code:

- Use TypeScript
- Avoid any
- Create reusable components
- Follow feature architecture
- Generate loading states
- Generate error states
- Generate empty states
- Include strong typing
- Use React Query for API calls
- Use Zod for validation
- Use NativeWind for styling

Do not generate placeholder architecture.

Generate production-quality code.

---

# Code Review Checklist

Before generating code verify:

✓ No any types

✓ No duplicated logic

✓ Proper error handling

✓ React Query usage

✓ Jotai usage only for client state

✓ Responsive UI

✓ Accessibility support

✓ Type-safe API models

✓ Feature-oriented structure

✓ Production-ready implementation
