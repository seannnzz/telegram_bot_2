# Singapore Weather Telegram Bot

## Overview

This is a fully functional Telegram bot that provides real-time weather data from Singapore's government APIs. The bot offers commands to query rainfall, wind speed, and wind direction data from various weather stations across Singapore. It's built using Python with the python-telegram-bot library and integrates with Singapore's Open Data APIs.

**Status**: ✅ **OPERATIONAL** - Bot is running and successfully connected to Telegram servers.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes

**July 9, 2025 - Bot Implementation Completed:**
- ✅ Created complete Singapore Weather Telegram Bot
- ✅ Implemented all weather data APIs (rainfall, wind speed, wind direction)
- ✅ Added comprehensive command handlers (/start, /help, /weather, /rainfall, /windspeed, /winddirection, /stations)
- ✅ Fixed python-telegram-bot version compatibility (downgraded to 20.8)
- ✅ Successfully configured with user's Telegram bot token
- ✅ Bot is operational and polling for updates

**July 9, 2025 - Enhanced Features Added:**
- ✅ Added "all" option to /rainfall, /windspeed, and /winddirection commands
- ✅ Created new /wind command showing complete wind data from all stations
- ✅ Updated help and start messages with new functionality
- ✅ Enhanced station data display with comprehensive sorting and formatting
- ✅ Improved error messages to include "all" option guidance

**July 10, 2025 - Wind Command Enhancement:**
- ✅ Fixed Flask dependency issue causing bot startup failure
- ✅ Added station-specific functionality to /wind command
- ✅ Updated /wind command to support station queries and "all" option
- ✅ Enhanced help documentation with new wind command capabilities
- ✅ Improved station search functionality with detailed wind data display

## System Architecture

The application follows a modular architecture with clear separation of concerns:

- **Bot Layer**: Handles Telegram bot interactions and command processing
- **API Layer**: Manages external API calls to Singapore government weather services
- **Configuration Layer**: Centralizes settings, mappings, and constants
- **Main Application**: Orchestrates the bot lifecycle and handler registration

The system uses an asynchronous architecture to handle multiple concurrent requests efficiently, leveraging Python's asyncio and aiohttp libraries.

## Key Components

### 1. Bot Handlers (`bot_handlers.py`)
- **Purpose**: Processes Telegram commands and formats responses
- **Key Features**:
  - Command handlers for `/start`, `/help`, `/weather`, `/rainfall`, `/windspeed`, `/winddirection`, `/stations`
  - Message formatting with Markdown support
  - Error handling and user-friendly responses
  - Pagination for large datasets

### 2. Weather API Client (`weather_api.py`)
- **Purpose**: Interfaces with Singapore government weather APIs
- **Key Features**:
  - Asynchronous HTTP client using aiohttp
  - Retry logic for failed requests
  - Context manager for proper resource cleanup
  - Support for multiple weather data types (rainfall, wind speed, wind direction)

### 3. Configuration Management (`config.py`)
- **Purpose**: Centralizes all configuration settings
- **Key Features**:
  - Environment variable management for bot token
  - API endpoint definitions
  - Station name aliases for user-friendly commands
  - Wind direction mappings
  - Message formatting constants

### 4. Main Application (`main.py`)
- **Purpose**: Application entry point and bot lifecycle management
- **Key Features**:
  - Bot initialization and configuration
  - Handler registration
  - Logging setup
  - Polling mechanism for message processing

## Data Flow

1. **User Input**: User sends command via Telegram
2. **Command Processing**: Bot handlers parse and validate commands
3. **API Request**: Weather API client fetches data from Singapore government APIs
4. **Data Processing**: Raw API data is processed and formatted
5. **Response Generation**: Formatted response is sent back to user via Telegram

## External Dependencies

### Primary Dependencies
- **python-telegram-bot**: Telegram bot framework
- **aiohttp**: Asynchronous HTTP client for API calls
- **asyncio**: Asynchronous programming support

### External APIs
- **Singapore Open Data APIs**:
  - Rainfall API: `https://api-open.data.gov.sg/v2/real-time/api/rainfall`
  - Wind Speed API: `https://api-open.data.gov.sg/v2/real-time/api/wind-speed`
  - Wind Direction API: `https://api-open.data.gov.sg/v2/real-time/api/wind-direction`

### Environment Variables
- `TELEGRAM_BOT_TOKEN`: Required for bot authentication

## Deployment Strategy

The application is designed for simple deployment with minimal configuration:

1. **Environment Setup**: Set the `TELEGRAM_BOT_TOKEN` environment variable
2. **Dependency Installation**: Install required Python packages
3. **Execution**: Run `main.py` to start the bot
4. **Monitoring**: Uses Python logging for operational visibility

### Deployment Considerations
- **Stateless Design**: No persistent storage required
- **Resource Management**: Proper cleanup of HTTP sessions
- **Error Handling**: Comprehensive error handling for API failures
- **Scalability**: Asynchronous architecture supports concurrent users
- **Reliability**: Retry logic for API calls and graceful error handling

### Production Readiness
- Configurable timeouts and retry mechanisms
- Structured logging for debugging
- Environment-based configuration
- Graceful shutdown handling
- Message length limits to prevent Telegram API issues