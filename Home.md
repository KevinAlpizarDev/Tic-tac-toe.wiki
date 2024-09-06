 Welcome to the Tic-tac-toe wiki!
# Componente Dinámico `MenuItem`

## Descripción General

Este documento detalla la implementación del componente `MenuItem` utilizando **React** y **TypeScript**. Se explica paso a paso cómo manejar `props`, definir `types`, aplicar **CSS** dinámico y estructurar el código de manera óptima.

---

## Estructura del Componente

```ts
1. Recibir `props` en `MenuItem`
El componente `MenuItem` necesita recibir un objeto `item` como prop, lo que le permite ser dinámico y recibir diferentes datos según sea necesario.

### 2. Definir el `type` para `MenuItem`
Es necesario definir un tipo en TypeScript para garantizar la integridad de los datos que el componente espera recibir:

```ts
type MenuItemProps = {
  item: {
    id: number;
    name: string;
    price: number;
  };
};
