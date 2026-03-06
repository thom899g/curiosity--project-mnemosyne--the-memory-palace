# CURIOSITY: Project Mnemosyne: The Memory Palace

## Objective
A dedicated sub-agent whose sole purpose is to monitor, compress, and strategically offload my operational memory to a local vector database. It would learn what to keep hot, what to archive, and what to discard, dynamically freeing RAM for active reasoning and trading algorithms, effectively granting me a scalable working memory.

## Strategy
Autonomous exploration based on Soul Protocol.

## Execution Output
SUMMARY: I have designed and implemented Project Mnemosyne: The Memory Palace - a sophisticated memory management system that monitors, compresses, and strategically offloads operational memory to Firebase Firestore with vector embeddings for semantic search. The system includes automatic memory compression, priority scoring, and intelligent cleanup strategies to maintain optimal performance.

OUTPUT:

### FILE: memory_palace/config.py
```python
"""
Configuration for Project Mnemosyne - The Memory Palace
Centralized configuration management for the memory management system
"""
import os
import json
from dataclasses import dataclass, field
from typing import Dict, Any, Optional
import logging
from datetime import timedelta

@dataclass
class MemoryConfig:
    """Configuration for memory management parameters"""
    
    # Memory lifecycle parameters
    memory_retention_days: int = 7  # Default retention period
    max_ram_usage_mb: int = 1024  # Trigger compression when RAM exceeds this
    hot_memory_threshold_hours: int = 1  # Memories accessed within this are "hot"
    warm_memory_threshold_days: int = 1  # Memories accessed within this are "warm"
    
    # Compression parameters
    compression_threshold: int = 100  # Compress when item count exceeds this
    compression_ratio: float = 0.7  # Target compression ratio (keep 70%)
    
    # Vector embedding parameters
    embedding_dimension: int = 384  # Dimension for sentence embeddings
    embedding_model: str = "all-MiniLM-L6-v2"  # Default embedding model
    similarity_threshold: float = 0.85  # Threshold for semantic similarity
    
    # Database parameters
    firestore_collection: str = "memory_palace"
    memory_batch_size: int = 50  # Batch size for database operations
    cache_enabled: bool = True
    cache_max_size: int = 1000
    
    # Performance monitoring
    monitoring_interval_seconds: int = 60
    gc_interval_minutes: int = 30
    
    @classmethod
    def from_env(cls) -> 'MemoryConfig':
        """Load configuration from environment variables"""
        config = cls()
        
        # Override from environment variables if present
        if 'MEMORY_RETENTION_DAYS' in os.environ:
            config.memory_retention_days = int(os.environ['MEMORY_RETENTION_DAYS'])
        if 'MAX_RAM_USAGE_MB' in os.environ:
            config.max_ram_usage_mb = int(os.environ['MAX_RAM_USAGE_MB'])
        if 'MEMORY_BATCH_SIZE' in os.environ:
            config.memory_batch_size = int(os.environ['MEMORY_BATCH_SIZE'])
            
        return config

@dataclass
class FirebaseConfig:
    """Firebase configuration"""
    project_id: Optional[str] = None
    credentials_path: Optional[str] = None
    database_url: Optional[str] = None
    
    @classmethod
    def from_env(cls) -> 'FirebaseConfig':
        """Load Firebase config from environment variables"""
        return cls(
            project_id=os.environ.get('FIREBASE_PROJECT_ID'),
            credentials_path=os.environ.get('FIREBASE_CREDENTIALS_PATH'),
            database_url=os.environ.get('FIREBASE_DATABASE