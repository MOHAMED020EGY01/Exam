# Exam Platform

A course and exam management platform built with **Laravel 12**, **Inertia** and **TypeScript**.

## Features

- Course management (create, view, update, delete)
- Exams attached to courses, with exam download
- Exam clipboard tools: paste, move and duplicate exams between courses
- Question clipboard tools: paste, move, duplicate and delete questions
- Authentication with Laravel Sanctum

## Tech Stack

- PHP ^8.2, Laravel ^12.0
- Inertia.js (inertia-laravel ^3.1) with a TypeScript frontend
- MySQL, Vite

## Getting Started

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm run build
php artisan serve
```

## Status

Active personal project. Features above are taken from the current routes and dependencies in this repository.
