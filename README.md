# FITGUIDEBOT_LIVE

A Flask-based web application that provides an intelligent vehicle parts search engine using Retrieval-Augmented Generation (RAG) with OpenAI and FAISS vector search. The system specializes in speaker category mapping and supports client-specific customizations.

## Features

- **Intelligent Search**: Uses RAG technology with OpenAI embeddings and FAISS for fast, accurate vehicle parts search
- **Client-Specific Mapping**: Dynamic speaker category URL mapping based on client configurations
- **Database Integration**: Connects to SQL Server for vehicle data and client mappings
- **User Request Management**: Stores user search requests and history
- **RESTful API**: Provides endpoints for search, embedding, and data management
- **Scheduled Updates**: Automatic incremental index updates using APScheduler
- **CORS Support**: Cross-origin resource sharing for web integration

## Installation

### Prerequisites

- Python 3.8+
- SQL Server database
- OpenAI API key

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/FITGUIDEBOT_LIVE.git
   cd FITGUIDEBOT_LIVE
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Configure environment variables:
   - Copy `env` file and update with your settings
   - Set OpenAI API key
   - Configure database connection strings

4. Initialize the database:
   ```bash
   python setup_production_client.py
   ```

5. Run the application:
   ```bash
   python app.py
   ```

## Usage

### API Endpoints

#### Search
- `POST /search`: Perform vehicle parts search
  - Parameters: `query`, `clientUserUID` (optional), `session_id` (optional)

#### Embedding
- `POST /embed`: Generate embeddings for text
- `GET /embed`: Serve embedding interface

#### Data Management
- `POST /update_index`: Manually trigger index updates
- `GET /health`: Health check endpoint

### Web Interface

Access the web interface at `http://localhost:5000` for:
- Search interface
- Embedding tools
- Test pages

## Project Structure

```
├── app.py                 # Main Flask application
├── rag_engine.py          # RAG search engine implementation
├── database_manager.py    # Database operations
├── config.py              # Configuration settings
├── scheduler.py           # Background task scheduler
├── check_client_db.py     # Database validation script
├── setup_production_client.py  # Production setup
├── requirements.txt       # Python dependencies
├── data/
│   ├── faiss_index/       # Vector search indices
│   ├── sql/               # Database schemas
│   ├── search_cache.json  # Search caching
│   └── user_requests.csv  # User request logs
├── docs/
│   └── SPEAKER_CATEGORY_MAPPING.md  # Mapping documentation
├── scripts/
│   └── diagnose_odbc.py   # ODBC diagnostics
├── static/                # Static web assets
└── templates/             # HTML templates
```

## Configuration

Update the `env` file with:
- `OPENAI_API_KEY`: Your OpenAI API key
- Database connection strings
- Flask secret key
- Other environment-specific settings

## Database Schema

The application uses two main tables:
- `WI_SPEAKER_CATEGORY_MAPPING`: Client-specific speaker mappings
- `WI_ONBOARD_DETAILS`: Client onboarding information

See `docs/SPEAKER_CATEGORY_MAPPING.md` for detailed schema information.

## Testing

Run tests with:
```bash
python test_validation.py
python test_speaker_category_mapping.py
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

[Add your license here]

## Support

For issues or questions, please open a GitHub issue.
