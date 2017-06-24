# Overview

## Game

A Game represents a match between two players. Games are made up of turns in which players alternate making decisions and playing cards from a defined card pool.

## Turn

Turn is a grouping of phases performed by a player.

## Phase

A Phase is a segment of a turn that defines the allowed player actions and describes any system initiated modification to the game state.

## Action

An action describes what happens when a player chooses to performs one of the allowed operations when playing the game.

The game presents to a player a list of actions that can be performed.

The game performs a sequence of operations as a result of a player deciding to execute a particular action.a

## Zone

A Zone is an area that can contain cards. Cards are moved in and out of zones by initiating zone transfers. The execution of zone transfers emit events that other game objects can observe and augment.

## Card

A Card configures a list of attributes and abilities that make up each unique card in the game.

## Ability

Ability are composed with and alongside one another to represent descriptions of how the game state is modified as a result of performing the instructions on a card.