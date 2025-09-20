# FastAPI + SQLAlchemy: Complete Feature Breakdown

## 1. 🔹 Core Database Integration

### **Declarative ORM models with `Base = declarative_base()`**
```python
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy import Column, Integer, String, DateTime

Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    username = Column(String(50), unique=True)
    email = Column(String(100))
    created_at = Column(DateTime)
```
**What it does**: Creates a base class for all your database models. Each model class inherits from this base and represents a database table.
**Why use it**: Provides a clean, Python-class-based way to define database schemas instead of writing raw SQL CREATE TABLE statements.

### **Async & Sync Support**
```python
# Async Session
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine

async_engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")

# Sync Session  
from sqlalchemy.orm import sessionmaker

engine = create_engine("postgresql://user:pass@localhost/db")
SessionLocal = sessionmaker(bind=engine)
```
**What it does**: Allows you to choose between blocking (sync) and non-blocking (async) database operations.
**Why use it**: Async prevents your API from freezing while waiting for database responses, enabling thousands of concurrent requests. Sync is simpler for basic CRUD operations.

### **Database connection pooling with `create_engine()`**
```python
engine = create_engine(
    "postgresql://user:pass@localhost/db",
    pool_size=10,          # Keep 10 connections open
    max_overflow=20,       # Allow 20 additional connections when needed
    pool_recycle=3600,     # Refresh connections every hour
    pool_pre_ping=True     # Test connections before use
)
```
**What it does**: Maintains a pool of ready-to-use database connections instead of creating new ones for each request.
**Why use it**: Dramatically improves performance by reusing connections. Without pooling, each API request would waste time establishing a new database connection.

### **Multiple database support**
```python
# PostgreSQL
engine_pg = create_engine("postgresql://user:pass@localhost/db")

# MySQL
engine_mysql = create_engine("mysql+pymysql://user:pass@localhost/db")

# SQLite
engine_sqlite = create_engine("sqlite:///./test.db")

# Oracle
engine_oracle = create_engine("oracle://user:pass@localhost:1521/db")
```
**What it does**: SQLAlchemy can connect to different database systems using the same Python code.
**Why use it**: You can switch databases without rewriting your application code. Great for using SQLite in development and PostgreSQL in production.

---

## 2. 🔹 CRUD Operations

### **Create: Insert single/multiple records**
```python
# Single record
user = User(username="john", email="john@example.com")
session.add(user)
session.commit()

# Multiple records
users = [
    User(username="alice", email="alice@example.com"),
    User(username="bob", email="bob@example.com")
]
session.add_all(users)
session.commit()
```
**What it does**: Adds new records to your database tables.
**Why use it**: ORM handles the SQL INSERT statements automatically, with proper type conversion and validation.

### **Read: Query with `select()`, joins, filters, order by, group by**
```python
# Basic select
users = session.query(User).all()

# With filters
active_users = session.query(User).filter(User.is_active == True).all()

# With joins
from sqlalchemy.orm import joinedload
users_with_posts = session.query(User).options(joinedload(User.posts)).all()

# With ordering
users_by_name = session.query(User).order_by(User.username).all()

# With grouping
user_counts = session.query(User.department, func.count(User.id)).group_by(User.department).all()
```
**What it does**: Retrieves data from database with complex filtering, sorting, and aggregation.
**Why use it**: Provides a Python-like interface for complex SQL queries without writing raw SQL.

### **Update: Update single/multiple rows**
```python
# Update single record
user = session.query(User).filter(User.id == 1).first()
user.email = "newemail@example.com"
session.commit()

# Update multiple records
session.query(User).filter(User.is_active == False).update({"status": "inactive"})
session.commit()
```
**What it does**: Modifies existing records in the database.
**Why use it**: Handles UPDATE SQL statements with proper type checking and relationship updates.

### **Delete: Remove records safely**
```python
# Delete single record
user = session.query(User).filter(User.id == 1).first()
session.delete(user)
session.commit()

# Delete multiple records
session.query(User).filter(User.created_at < old_date).delete()
session.commit()
```
**What it does**: Removes records from database tables.
**Why use it**: Ensures referential integrity and handles cascade deletions automatically.

### **Bulk operations: `bulk_insert_mappings()`, `bulk_save_objects()`**
```python
# Bulk insert - fastest for large datasets
user_data = [
    {"username": "user1", "email": "user1@example.com"},
    {"username": "user2", "email": "user2@example.com"},
    # ... thousands of records
]
session.bulk_insert_mappings(User, user_data)

# Bulk save objects - with ORM features
users = [User(username=f"user{i}") for i in range(1000)]
session.bulk_save_objects(users)
```
**What it does**: Inserts thousands of records efficiently in single database operations.
**Why use it**: Up to 100x faster than individual insert operations for large datasets.

---

## 3. 🔹 Relationships

### **One-to-One, One-to-Many, Many-to-Many with `relationship()` & `ForeignKey`**
```python
# One-to-Many: User has many Posts
class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    posts = relationship("Post", back_populates="author")

class Post(Base):
    __tablename__ = "posts"
    id = Column(Integer, primary_key=True)
    user_id = Column(Integer, ForeignKey("users.id"))
    author = relationship("User", back_populates="posts")

# Many-to-Many: Users have many Roles
user_roles = Table('user_roles', Base.metadata,
    Column('user_id', Integer, ForeignKey('users.id')),
    Column('role_id', Integer, ForeignKey('roles.id'))
)

class User(Base):
    roles = relationship("Role", secondary=user_roles, back_populates="users")
```
**What it does**: Defines how database tables are related to each other.
**Why use it**: Navigate between related data using Python attributes instead of writing JOIN queries.

### **Eager vs Lazy loading (`joinedload`, `selectinload`, etc.)**
```python
# Lazy loading (default) - queries database when accessed
user = session.query(User).first()
posts = user.posts  # Triggers separate query

# Eager loading - loads related data in initial query
user = session.query(User).options(joinedload(User.posts)).first()
posts = user.posts  # No additional query

# Select in loading - efficient for collections
users = session.query(User).options(selectinload(User.posts)).all()
```
**What it does**: Controls when related data is loaded from the database.
**Why use it**: Prevents N+1 query problems where accessing related data triggers dozens of extra database queries.

### **Association tables for many-to-many**
```python
# Association table with extra columns
class UserRole(Base):
    __tablename__ = 'user_roles'
    user_id = Column(Integer, ForeignKey('users.id'), primary_key=True)
    role_id = Column(Integer, ForeignKey('roles.id'), primary_key=True)
    assigned_at = Column(DateTime, default=datetime.utcnow)
    assigned_by = Column(Integer, ForeignKey('users.id'))
    
    user = relationship("User", back_populates="user_roles")
    role = relationship("Role", back_populates="user_roles")
```
**What it does**: Creates intermediate tables that can store additional information about the relationship.
**Why use it**: When the relationship itself has properties (like when a user was assigned a role).

### **Cascade deletes/updates**
```python
class User(Base):
    posts = relationship("Post", cascade="all, delete-orphan")

# When user is deleted, all their posts are automatically deleted too
user = session.query(User).first()
session.delete(user)  # Also deletes all user's posts
session.commit()
```
**What it does**: Automatically handles related record deletions/updates when parent records change.
**Why use it**: Maintains data consistency without writing manual cleanup code.

---

## 4. 🔹 Dependency Injection with FastAPI

### **`Depends(get_db)` pattern for scoped DB sessions**
```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/users/{user_id}")
def read_user(user_id: int, db: Session = Depends(get_db)):
    return db.query(User).filter(User.id == user_id).first()
```
**What it does**: Automatically provides a database session to each API endpoint.
**Why use it**: Ensures each request gets its own database connection that's properly cleaned up.

### **Context-managed sessions with `yield`**
```python
def get_db():
    db = SessionLocal()
    try:
        yield db  # Provides session to endpoint
    except Exception:
        db.rollback()  # Rollback on error
        raise
    finally:
        db.close()  # Always close session
```
**What it does**: Handles session lifecycle automatically with proper error handling.
**Why use it**: Prevents database connection leaks and ensures transactions are properly rolled back on errors.

### **Middleware-based session handling for global transactions**
```python
@app.middleware("http")
async def db_session_middleware(request: Request, call_next):
    request.state.db = SessionLocal()
    try:
        response = await call_next(request)
        request.state.db.commit()
        return response
    except Exception:
        request.state.db.rollback()
        raise
    finally:
        request.state.db.close()
```
**What it does**: Manages database transactions at the request level across all endpoints.
**Why use it**: Ensures all database operations in a request are committed together or all rolled back on error.

### **Async DB session injection**
```python
async def get_async_db():
    async with AsyncSessionLocal() as session:
        yield session

@app.get("/users/{user_id}")
async def read_user(user_id: int, db: AsyncSession = Depends(get_async_db)):
    result = await db.execute(select(User).where(User.id == user_id))
    return result.scalar_one_or_none()
```
**What it does**: Provides async database sessions for non-blocking database operations.
**Why use it**: Allows handling thousands of concurrent requests without blocking threads.

---

## 5. 🔹 Query Features

### **Filtering: `filter()`, `where()`**
```python
# Basic filtering
users = session.query(User).filter(User.age > 18).all()

# Multiple conditions
users = session.query(User).filter(
    User.age > 18,
    User.is_active == True,
    User.email.like('%@gmail.com')
).all()

# Complex conditions
from sqlalchemy import and_, or_
users = session.query(User).filter(
    or_(User.age > 65, and_(User.age < 18, User.has_parent_permission == True))
).all()
```
**What it does**: Filters database records based on conditions (equivalent to SQL WHERE clause).
**Why use it**: Retrieve only the data you need instead of loading entire tables.

### **Sorting: `order_by()`**
```python
# Single column sort
users = session.query(User).order_by(User.username).all()

# Multiple column sort
users = session.query(User).order_by(User.department, User.username.desc()).all()

# Dynamic sorting
sort_column = getattr(User, sort_field)
users = session.query(User).order_by(sort_column).all()
```
**What it does**: Orders query results by one or more columns.
**Why use it**: Control the order of results for user interfaces, reports, and APIs.

### **Pagination: `limit()`, `offset()`**
```python
def get_users_page(page: int = 1, page_size: int = 10):
    offset = (page - 1) * page_size
    users = session.query(User).offset(offset).limit(page_size).all()
    total = session.query(User).count()
    return {"users": users, "total": total, "page": page}
```
**What it does**: Splits large result sets into manageable pages.
**Why use it**: Prevents loading millions of records at once, improves API response times and user experience.

### **Aggregation: `func.count()`, `sum()`, `avg()`, etc.**
```python
from sqlalchemy import func

# Count records
total_users = session.query(func.count(User.id)).scalar()

# Sum values
total_sales = session.query(func.sum(Order.amount)).scalar()

# Average values
avg_age = session.query(func.avg(User.age)).scalar()

# Group by with aggregation
dept_counts = session.query(
    User.department, 
    func.count(User.id)
).group_by(User.department).all()
```
**What it does**: Performs mathematical calculations on groups of records.
**Why use it**: Generate reports, statistics, and analytics directly in the database.

### **Window functions: `over()`**
```python
from sqlalchemy import func

# Rank users by salary within each department
ranked_users = session.query(
    User.name,
    User.department,
    User.salary,
    func.rank().over(
        partition_by=User.department,
        order_by=User.salary.desc()
    ).label('rank')
).all()

# Running total
running_totals = session.query(
    Order.date,
    Order.amount,
    func.sum(Order.amount).over(
        order_by=Order.date
    ).label('running_total')
).all()
```
**What it does**: Performs calculations across related rows without grouping them.
**Why use it**: Create rankings, running totals, and other complex analytics that require row-by-row calculations.

### **CTEs (Common Table Expressions): `cte()`**
```python
# Recursive CTE for hierarchical data
hierarchy_cte = session.query(
    Employee.id,
    Employee.name,
    Employee.manager_id,
    literal(0).label('level')
).filter(Employee.manager_id == None).cte(name='hierarchy', recursive=True)

hierarchy_alias = aliased(hierarchy_cte, name='h')
employee_alias = aliased(Employee, name='e')

hierarchy_cte = hierarchy_cte.union_all(
    session.query(
        employee_alias.id,
        employee_alias.name,
        employee_alias.manager_id,
        (hierarchy_alias.c.level + 1).label('level')
    ).join(hierarchy_alias, employee_alias.manager_id == hierarchy_alias.c.id)
)
```
**What it does**: Creates temporary named result sets that can be referenced multiple times in a query.
**Why use it**: Simplifies complex queries, especially for hierarchical data like organization charts or category trees.

### **Subqueries: `select().subquery()`**
```python
# Find users with above-average order amounts
avg_order = session.query(func.avg(Order.amount)).scalar_subquery()

users_above_avg = session.query(User).join(Order).filter(
    Order.amount > avg_order
).all()

# Correlated subquery
users_with_recent_orders = session.query(User).filter(
    session.query(Order).filter(
        Order.user_id == User.id,
        Order.created_at > recent_date
    ).exists()
).all()
```
**What it does**: Embeds one query inside another for complex filtering and calculations.
**Why use it**: Performs complex logic that requires multiple data lookups in a single database round trip.

### **Hybrid properties & expressions**
```python
class User(Base):
    __tablename__ = 'users'
    first_name = Column(String(50))
    last_name = Column(String(50))
    
    @hybrid_property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"
    
    @full_name.expression
    def full_name(cls):
        return cls.first_name + ' ' + cls.last_name

# Can query by computed property
users = session.query(User).filter(User.full_name.like('%John%')).all()
```
**What it does**: Creates computed properties that work both on Python objects and in SQL queries.
**Why use it**: Encapsulates business logic in your models while maintaining queryability.

---

## 6. 🔹 Schema Integration

### **Pydantic models for request/response validation**
```python
from pydantic import BaseModel, EmailStr
from typing import List, Optional

class UserCreate(BaseModel):
    username: str
    email: EmailStr
    age: Optional[int] = None

class UserResponse(BaseModel):
    id: int
    username: str
    email: str
    created_at: datetime
    
    class Config:
        from_attributes = True  # Allows conversion from SQLAlchemy objects
```
**What it does**: Defines the structure and validation rules for API request and response data.
**Why use it**: Ensures data quality, provides automatic documentation, and gives clear error messages for invalid data.

### **Automatic request parsing into SQLAlchemy objects**
```python
@app.post("/users/", response_model=UserResponse)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    # Pydantic validates input automatically
    db_user = User(**user.dict())  # Convert Pydantic to SQLAlchemy
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user  # Automatically converts to Pydantic response
```
**What it does**: Automatically converts between Pydantic models (for API) and SQLAlchemy models (for database).
**Why use it**: Reduces boilerplate code and ensures consistency between API contracts and database operations.

### **Serialization with Pydantic schemas**
```python
class PostResponse(BaseModel):
    id: int
    title: str
    content: str
    author: UserResponse  # Nested schema
    tags: List[str]
    
    class Config:
        from_attributes = True

# Automatically serializes complex objects
post = db.query(Post).options(joinedload(Post.author)).first()
return PostResponse.from_orm(post)  # Handles nested relationships
```
**What it does**: Converts complex database objects with relationships into JSON-serializable dictionaries.
**Why use it**: Handles complex nested data structures automatically, ensuring consistent API responses.

### **Nested schemas with relationships**
```python
class UserWithPosts(BaseModel):
    id: int
    username: str
    posts: List[PostResponse] = []
    profile: Optional[UserProfileResponse] = None
    
    class Config:
        from_attributes = True

# Returns user with all their posts and profile
user_with_data = db.query(User).options(
    joinedload(User.posts),
    joinedload(User.profile)
).first()
return UserWithPosts.from_orm(user_with_data)
```
**What it does**: Serializes related data in a single response, handling complex object graphs.
**Why use it**: Reduces API calls by returning related data together, while maintaining clear data structure.

### **Enum field mapping**
```python
from enum import Enum

class UserStatus(str, Enum):
    ACTIVE = "active"
    INACTIVE = "inactive"
    SUSPENDED = "suspended"

class User(Base):
    status = Column(Enum(UserStatus), default=UserStatus.ACTIVE)

class UserResponse(BaseModel):
    status: UserStatus  # Automatically validates enum values
```
**What it does**: Ensures only valid enum values are used in both database and API.
**Why use it**: Prevents invalid status values, provides autocomplete in IDEs, and clear API documentation.

---

## 7. 🔹 Transactions & Session Handling

### **Automatic transaction rollback on exceptions**
```python
@app.post("/transfer/")
def transfer_money(transfer: TransferRequest, db: Session = Depends(get_db)):
    try:
        # All operations in single transaction
        sender = db.query(Account).filter(Account.id == transfer.sender_id).first()
        receiver = db.query(Account).filter(Account.id == transfer.receiver_id).first()
        
        sender.balance -= transfer.amount
        receiver.balance += transfer.amount
        
        # Create transaction record
        transaction = Transaction(
            sender_id=transfer.sender_id,
            receiver_id=transfer.receiver_id,
            amount=transfer.amount
        )
        db.add(transaction)
        db.commit()  # All changes saved together
        
    except Exception:
        db.rollback()  # All changes undone
        raise HTTPException(status_code=400, detail="Transfer failed")
```
**What it does**: Groups multiple database operations so they all succeed or all fail together.
**Why use it**: Critical for data consistency - prevents partial updates that leave data in invalid states.

### **Commit/rollback control with `session.begin()`**
```python
def complex_business_operation(db: Session):
    with db.begin():  # Explicit transaction control
        # Step 1: Update inventory
        product = db.query(Product).filter(Product.id == product_id).first()
        if product.stock < quantity:
            raise InsufficientStock()
        product.stock -= quantity
        
        # Step 2: Create order
        order = Order(product_id=product_id, quantity=quantity)
        db.add(order)
        
        # Step 3: Send notification (if this fails, everything rolls back)
        send_notification(order)
        
    # Transaction automatically committed if no exception
```
**What it does**: Provides explicit control over transaction boundaries for complex operations.
**Why use it**: Ensures complex multi-step operations are atomic - either everything succeeds or nothing changes.

### **Savepoints**
```python
def nested_transaction_example(db: Session):
    savepoint1 = db.begin_nested()  # Create savepoint
    try:
        # Some risky operation
        risky_update()
        savepoint1.commit()
    except Exception:
        savepoint1.rollback()  # Only rollback to savepoint, not entire transaction
        
    # Continue with rest of transaction
    safe_operation()
    db.commit()
```
**What it does**: Creates intermediate rollback points within a larger transaction.
**Why use it**: Allows partial rollback when some operations fail but you want to continue the transaction.

### **Session scoping (`scoped_session`)**
```python
from sqlalchemy.orm import scoped_session

Session = scoped_session(sessionmaker(bind=engine))

def get_scoped_session():
    return Session  # Returns same session for current thread

# Automatically handles session per thread/request
session = get_scoped_session()
user = session.query(User).first()
Session.remove()  # Clean up when done
```
**What it does**: Manages database sessions at application level, ensuring one session per thread/request.
**Why use it**: Prevents session conflicts in multi-threaded applications and ensures proper cleanup.

### **Async transactional context managers**
```python
async def async_transaction_example():
    async with AsyncSessionLocal() as session:
        async with session.begin():
            # All async operations in transaction
            result1 = await session.execute(select(User).where(User.id == 1))
            user = result1.scalar_one()
            
            user.email = "new@example.com"
            
            result2 = await session.execute(select(Post).where(Post.user_id == user.id))
            posts = result2.scalars().all()
            
            for post in posts:
                post.updated_at = datetime.utcnow()
                
        # Transaction auto-committed here
```
**What it does**: Manages async database transactions with proper resource cleanup.
**Why use it**: Essential for async applications to prevent connection leaks and ensure transaction integrity.

---

## 8. 🔹 Alembic Migrations

### **Schema migrations integrated with SQLAlchemy**
```python
# alembic/versions/001_create_users_table.py
def upgrade():
    op.create_table('users',
        sa.Column('id', sa.Integer(), primary_key=True),
        sa.Column('username', sa.String(50), unique=True),
        sa.Column('email', sa.String(100)),
        sa.Column('created_at', sa.DateTime())
    )

def downgrade():
    op.drop_table('users')
```
**What it does**: Creates version-controlled database schema changes that can be applied or reversed.
**Why use it**: Allows safe deployment of database changes across environments (dev, staging, production).

### **Autogenerate migrations from model changes**
```bash
# After changing SQLAlchemy models
alembic revision --autogenerate -m "Add user profile table"

# Alembic automatically detects:
# - New tables/columns
# - Removed tables/columns  
# - Changed column types
# - New indexes/constraints
```
**What it does**: Automatically creates migration scripts by comparing current models to database schema.
**Why use it**: Saves time and reduces errors by generating migrations from code changes instead of writing SQL manually.

### **Versioned migrations for production**
```bash
# Check current version
alembic current

# Upgrade to latest
alembic upgrade head

# Upgrade to specific version
alembic upgrade ae1027a6acf

# Downgrade to previous version
alembic downgrade -1

# Show migration history
alembic history
```
**What it does**: Tracks which migrations have been applied and allows controlled schema evolution.
**Why use it**: Essential for production deployments - ensures all environments have consistent database schemas.

### **Multiple database migrations**
```python
# alembic.ini
[app:main]
databases = main, users, analytics

# Separate migration directories for each database
alembic -n main upgrade head
alembic -n users upgrade head  
alembic -n analytics upgrade head
```
**What it does**: Manages migrations for multiple databases in a single application.
**Why use it**: Useful for microservices or applications with separate databases for different concerns.

---

## 9. 🔹 Performance Features

### **Query optimization (`selectinload`, `joinedload`)**
```python
# Bad: N+1 query problem
users = session.query(User).all()
for user in users:
    print(user.posts)  # Each access triggers new query

# Good: Eager loading
users = session.query(User).options(joinedload(User.posts)).all()
for user in users:
    print(user.posts)  # No additional queries

# For large collections
users = session.query(User).options(selectinload(User.posts)).all()
```
**What it does**: Controls how related data is loaded to minimize database queries.
**Why use it**: Can reduce query count from hundreds to just 1-2 queries, dramatically improving performance.

### **Bulk inserts/updates**
```python
# Slow: Individual operations
for user_data in large_dataset:
    user = User(**user_data)
    session.add(user)
session.commit()

# Fast: Bulk operations
session.bulk_insert_mappings(User, large_dataset)
session.commit()

# Bulk updates
session.query(User).filter(User.last_login < old_date).update({
    'is_active': False
})
```
**What it does**: Performs many database operations in single optimized commands.
**Why use it**: Can be 10-100x faster for large datasets by reducing database round trips.

### **Connection pooling**
```python
engine = create_engine(
    "postgresql://user:pass@localhost/db",
    pool_size=20,           # Always keep 20 connections ready
    max_overflow=30,        # Allow up to 30 more when busy
    pool_timeout=30,        # Wait 30 seconds for available connection
    pool_recycle=3600,      # Refresh connections every hour
    pool_pre_ping=True      # Test connections before using
)
```
**What it does**: Maintains a pool of ready database connections instead of creating new ones.
**Why use it**: Connection establishment is expensive - pooling can improve response times by 10-50ms per request.

### **Compiled queries**
```python
from sqlalchemy.orm import Query

# Pre-compile frequently used query
get_user_by_email = Query(User).filter(User.email == bindparam('email')).statement.compile()

# Reuse compiled query with different parameters
user1 = session.execute(get_user_by_email, {'email': 'user1@example.com'}).first()
user2 = session.execute(get_user_by_email, {'email': 'user2@example.com'}).first()
```
**What it does**: Pre-compiles SQL queries to avoid parsing overhead on repeated executions.
**Why use it**: Reduces CPU overhead for frequently executed queries, especially in high-traffic applications.

### **Index/constraint support**
```python
class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    email = Column(String(100), unique=True, index=True)  # Unique constraint + index
    username = Column(String(50), index=True)             # Regular index
    created_at = Column(DateTime, index=True)             # Index for date queries
    
    __table_args__ = (
        Index('ix_user_email_username', 'email', 'username'),  # Composite index
        CheckConstraint('age >= 0', name='check_age_positive'), # Check constraint
    )
```
**What it does**: Creates database indexes and constraints to optimize queries and ensure data integrity.
**Why use it**: Indexes can speed up queries by 100-1000x, constraints prevent invalid data from entering database.

---

## 10. 🔹 Async Features

### **AsyncSession for non-blocking I/O**
```python
from sqlalchemy.ext.asyncio import AsyncSession

async def get_user_async(db: AsyncSession, user_id: int):
    result = await db.execute(select(User).where(User.id == user_id))
    return result.scalar_one_or_none()

@app.get("/users/{user_id}")
async def read_user(user_id: int, db: AsyncSession = Depends(get_async_db)):
    user = await get_user_async(db, user_id)
    return user
```
**What it does**: Allows database operations without blocking the Python thread.
**Why use it**: Can handle thousands of concurrent requests while waiting for database responses.

### **Async queries with `await session.execute()`**
```python
async def complex_async_query(db: AsyncSession):
    # Multiple async queries
    users_result = await db.execute(
        select(User).where(User.is_active == True).order_by(User.username)
    )
    users = users_result.scalars().all()
    
    # Async aggregation
    count_result = await db.execute(select(func.count(User.id)))
    user_count = count_result.scalar()
    
    # Async relationship loading
    posts_result = await db.execute(
        select(Post).options(selectinload(Post.author)).where(Post.published == True)
    )
    posts = posts_result.scalars().all()
    
    return {"users": users, "count": user_count, "posts": posts}
```
**What it does**: Executes database queries asynchronously without blocking other operations.
**Why use it**: While one request waits for database, the server can process other requests, dramatically improving throughput.

### **Works with PostgreSQL + async drivers (asyncpg)**
```python
# Fast async PostgreSQL driver
DATABASE_URL = "postgresql+asyncpg://user:password@localhost/dbname"

async_engine = create_async_engine(
    DATABASE_URL,
    echo=True,  # Log SQL queries
    future=True  # Use modern SQLAlchemy 2.0 style
)

AsyncSessionLocal = async_sessionmaker(
    bind=async_engine,
    class_=AsyncSession,
    expire_on_commit=False
)
```
**What it does**: Uses the fastest PostgreSQL driver for Python async applications.
**Why use it**: asyncpg is 3-5x faster than traditional database drivers, crucial for high-performance APIs.

### **Concurrent queries with `asyncio.gather()`**
```python
async def get_dashboard_data(user_id: int, db: AsyncSession):
    # Run multiple queries concurrently
    user_task = db.execute(select(User).where(User.id == user_id))
    posts_task = db.execute(select(Post).where(Post.user_id == user_id))
    comments_task = db.execute(select(Comment).where(Comment.user_id == user_id))
    stats_task = db.execute(
        select(func.count(Post.id)).where(Post.user_id == user_id)
    )
    
    # Wait for all queries to complete
    user_result, posts_result, comments_result, stats_result = await asyncio.gather(
        user_task, posts_task, comments_task, stats_task
    )
    
    return {
        "user": user_result.scalar_one(),
        "posts": posts_result.scalars().all(),
        "comments": comments_result.scalars().all(),
        "post_count": stats_result.scalar()
    }
```
**What it does**: Runs multiple database queries simultaneously instead of sequentially.
**Why use it**: Reduces total response time from sum of all queries to time of slowest query.

---

## 11. 🔹 Advanced Features

### **Database sharding & multi-tenancy**
```python
# Horizontal sharding - distribute data across multiple databases
class ShardedSession:
    def __init__(self):
        self.shards = {
            'shard1': create_engine('postgresql://localhost/app_shard1'),
            'shard2': create_engine('postgresql://localhost/app_shard2'),
            'shard3': create_engine('postgresql://localhost/app_shard3')
        }
    
    def get_shard(self, user_id: int):
        shard_key = f"shard{(user_id % 3) + 1}"
        return self.shards[shard_key]

# Multi-tenancy - separate data per organization
class TenantManager:
    def get_session(self, tenant_id: str):
        engine = create_engine(f'postgresql://localhost/{tenant_id}_db')
        return sessionmaker(bind=engine)()

# Usage
def get_user_data(user_id: int, tenant_id: str):
    session = tenant_manager.get_session(tenant_id)
    return session.query(User).filter(User.id == user_id).first()
```
**What it does**: Distributes data across multiple databases for scalability or isolation.
**Why use it**: Handles millions of users by splitting data, or keeps customer data completely separate.

### **Row-Level Security (RLS) with PostgreSQL + SQLAlchemy filters**
```python
# PostgreSQL RLS setup
"""
CREATE POLICY user_isolation ON posts 
FOR ALL TO app_user 
USING (user_id = current_setting('app.current_user_id')::int);

ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
"""

# SQLAlchemy integration
def get_user_posts(current_user_id: int, db: Session):
    # Set RLS parameter
    db.execute(text(f"SET app.current_user_id = {current_user_id}"))
    
    # Query automatically filtered by RLS
    posts = db.query(Post).all()  # Only returns posts for current user
    return posts

# Alternative: Application-level filtering
def get_user_posts_filtered(current_user_id: int, db: Session):
    return db.query(Post).filter(Post.user_id == current_user_id).all()
```
**What it does**: Automatically filters database queries based on user permissions at the database level.
**Why use it**: Provides bulletproof security - impossible to accidentally expose other users' data.

### **Custom type mapping (JSON, UUID, ARRAY, JSONB)**
```python
from sqlalchemy.dialects.postgresql import UUID, JSONB, ARRAY
import uuid

class User(Base):
    __tablename__ = 'users'
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    preferences = Column(JSONB)  # Store complex JSON data
    tags = Column(ARRAY(String))  # Array of strings
    metadata = Column(JSON)  # Generic JSON field

# Usage
user = User(
    preferences={"theme": "dark", "notifications": True},
    tags=["developer", "python", "fastapi"],
    metadata={"created_from": "mobile_app", "version": "1.2.3"}
)

# Query JSON fields
dark_theme_users = session.query(User).filter(
    User.preferences['theme'].astext == 'dark'
).all()

# Query arrays
python_users = session.query(User).filter(
    User.tags.any('python')
).all()
```
**What it does**: Maps Python data types to specialized database column types.
**Why use it**: Store complex data structures efficiently with full query support.

### **Full-text search with PostgreSQL `TSVectorType`**
```python
from sqlalchemy_searchable import make_searchable
from sqlalchemy_utils.types import TSVectorType

make_searchable(Base.metadata)

class Article(Base):
    __tablename__ = 'articles'
    id = Column(Integer, primary_key=True)
    title = Column(String(255))
    content = Column(Text)
    search_vector = Column(TSVectorType('title', 'content'))

# Full-text search
def search_articles(query: str, db: Session):
    return db.query(Article).filter(
        Article.search_vector.op('@@')(func.plainto_tsquery(query))
    ).all()

# Usage
results = search_articles("python fastapi tutorial", db)
```
**What it does**: Provides Google-like search functionality for text content.
**Why use it**: Much faster than LIKE queries, supports ranking, stemming, and complex search queries.

### **Geospatial queries with PostGIS & `GeoAlchemy2`**
```python
from geoalchemy2 import Geometry
from geoalchemy2.functions import ST_DWithin, ST_GeomFromText

class Location(Base):
    __tablename__ = 'locations'
    id = Column(Integer, primary_key=True)
    name = Column(String(100))
    point = Column(Geometry('POINT'))

# Find locations within 1000 meters of a point
def find_nearby_locations(lat: float, lon: float, db: Session):
    point = f'POINT({lon} {lat})'
    return db.query(Location).filter(
        ST_DWithin(Location.point, ST_GeomFromText(point, 4326), 1000)
    ).all()

# Create location
new_location = Location(
    name="Coffee Shop",
    point=f'POINT({-122.4194 37.7749})'  # San Francisco coordinates
)
```
**What it does**: Enables geographic queries like "find nearest", "within radius", etc.
**Why use it**: Essential for location-based services, delivery apps, and geographic analytics.

### **Vector similarity search with `pgvector`**
```python
from pgvector.sqlalchemy import Vector
import numpy as np

class Document(Base):
    __tablename__ = 'documents'
    id = Column(Integer, primary_key=True)
    content = Column(Text)
    embedding = Column(Vector(1536))  # OpenAI embedding size

# Store document with embedding
def store_document_with_embedding(content: str, embedding: list, db: Session):
    doc = Document(content=content, embedding=embedding)
    db.add(doc)
    db.commit()

# Similarity search
def find_similar_documents(query_embedding: list, limit: int, db: Session):
    return db.query(Document).order_by(
        Document.embedding.cosine_distance(query_embedding)
    ).limit(limit).all()

# Usage with OpenAI embeddings
query_embedding = openai.Embedding.create(
    input="What is FastAPI?",
    model="text-embedding-ada-002"
)['data'][0]['embedding']

similar_docs = find_similar_documents(query_embedding, 5, db)
```
**What it does**: Enables AI-powered semantic search and similarity matching.
**Why use it**: Powers chatbots, recommendation systems, and semantic search applications.

### **Materialized views & refresh control**
```python
# Create materialized view in migration
def upgrade():
    op.execute("""
        CREATE MATERIALIZED VIEW user_stats AS
        SELECT 
            u.id,
            u.username,
            COUNT(p.id) as post_count,
            COUNT(c.id) as comment_count,
            MAX(p.created_at) as last_post_date
        FROM users u
        LEFT JOIN posts p ON u.id = p.user_id
        LEFT JOIN comments c ON u.id = c.user_id
        GROUP BY u.id, u.username
    """)

# Refresh materialized view
def refresh_user_stats(db: Session):
    db.execute(text("REFRESH MATERIALIZED VIEW user_stats"))
    db.commit()

# Query materialized view
class UserStats(Base):
    __tablename__ = 'user_stats'
    id = Column(Integer, primary_key=True)
    username = Column(String(50))
    post_count = Column(Integer)
    comment_count = Column(Integer)
    last_post_date = Column(DateTime)

def get_top_users(db: Session):
    return db.query(UserStats).order_by(UserStats.post_count.desc()).limit(10).all()
```
**What it does**: Pre-calculates complex queries and stores results for fast access.
**Why use it**: Dramatically speeds up complex reports and analytics by avoiding real-time calculation.

### **Event listeners & hooks (`before_insert`, `after_update`)**
```python
from sqlalchemy import event

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    username = Column(String(50))
    email = Column(String(100))
    created_at = Column(DateTime)
    updated_at = Column(DateTime)

# Automatically set timestamps
@event.listens_for(User, 'before_insert')
def set_created_at(mapper, connection, target):
    target.created_at = datetime.utcnow()
    target.updated_at = datetime.utcnow()

@event.listens_for(User, 'before_update')
def set_updated_at(mapper, connection, target):
    target.updated_at = datetime.utcnow()

# Send notifications
@event.listens_for(User, 'after_insert')
def send_welcome_email(mapper, connection, target):
    send_email_task.delay(target.email, "Welcome!")

# Audit logging
@event.listens_for(User, 'after_update')
def log_user_changes(mapper, connection, target):
    audit_log = AuditLog(
        table_name='users',
        record_id=target.id,
        action='update',
        changes=target._sa_instance_state.committed_state
    )
    # Log to separate session to avoid transaction conflicts
```
**What it does**: Automatically executes code when database operations occur.
**Why use it**: Implements cross-cutting concerns like auditing, notifications, and data validation.

---

## 12. 🔹 Enterprise Use Cases

### **Soft delete (archival models) with `is_active` flags**
```python
class SoftDeleteMixin:
    is_active = Column(Boolean, default=True)
    deleted_at = Column(DateTime, nullable=True)
    deleted_by = Column(Integer, ForeignKey('users.id'), nullable=True)

class User(Base, SoftDeleteMixin):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    username = Column(String(50))

# Soft delete implementation
def soft_delete_user(user_id: int, deleted_by_id: int, db: Session):
    user = db.query(User).filter(User.id == user_id).first()
    user.is_active = False
    user.deleted_at = datetime.utcnow()
    user.deleted_by = deleted_by_id
    db.commit()

# Query only active records
def get_active_users(db: Session):
    return db.query(User).filter(User.is_active == True).all()

# Restore deleted record
def restore_user(user_id: int, db: Session):
    user = db.query(User).filter(User.id == user_id).first()
    user.is_active = True
    user.deleted_at = None
    user.deleted_by = None
    db.commit()
```
**What it does**: Marks records as deleted instead of physically removing them from database.
**Why use it**: Enables data recovery, audit trails, and compliance with data retention policies.

### **Audit logs (track changes)**
```python
class AuditLog(Base):
    __tablename__ = 'audit_logs'
    id = Column(Integer, primary_key=True)
    table_name = Column(String(50))
    record_id = Column(Integer)
    action = Column(String(20))  # INSERT, UPDATE, DELETE
    old_values = Column(JSONB)
    new_values = Column(JSONB)
    changed_by = Column(Integer, ForeignKey('users.id'))
    changed_at = Column(DateTime, default=datetime.utcnow)

def create_audit_log(obj, action: str, old_values: dict, current_user_id: int, db: Session):
    audit = AuditLog(
        table_name=obj.__tablename__,
        record_id=obj.id,
        action=action,
        old_values=old_values,
        new_values={c.name: getattr(obj, c.name) for c in obj.__table__.columns},
        changed_by=current_user_id
    )
    db.add(audit)

# Usage in update endpoint
@app.put("/users/{user_id}")
def update_user(user_id: int, user_update: UserUpdate, current_user: User = Depends(get_current_user), db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    old_values = {c.name: getattr(user, c.name) for c in user.__table__.columns}
    
    for field, value in user_update.dict(exclude_unset=True).items():
        setattr(user, field, value)
    
    create_audit_log(user, "UPDATE", old_values, current_user.id, db)
    db.commit()
    return user
```
**What it does**: Records all changes to important data with who, what, when information.
**Why use it**: Required for compliance (SOX, HIPAA, GDPR), troubleshooting, and security investigations.

### **Multi-schema support (Postgres `schema` parameter)**
```python
# Different schemas for different environments or tenants
class User(Base):
    __tablename__ = 'users'
    __table_args__ = {'schema': 'tenant_1'}

class UserTenant2(Base):
    __tablename__ = 'users'
    __table_args__ = {'schema': 'tenant_2'}

# Dynamic schema assignment
def create_tenant_model(schema_name: str):
    class TenantUser(Base):
        __tablename__ = 'users'
        __table_args__ = {'schema': schema_name}
        id = Column(Integer, primary_key=True)
        username = Column(String(50))
    return TenantUser

# Usage
tenant_a_users = create_tenant_model('tenant_a')
tenant_b_users = create_tenant_model('tenant_b')

# Query specific tenant
def get_tenant_users(tenant_schema: str, db: Session):
    TenantUser = create_tenant_model(tenant_schema)
    return db.query(TenantUser).all()
```
**What it does**: Separates data into different PostgreSQL schemas within same database.
**Why use it**: Provides logical separation while maintaining single database instance - good for multi-tenant SaaS applications.

### **Data encryption at field level**
```python
from cryptography.fernet import Fernet
from sqlalchemy_utils import EncryptedType
from sqlalchemy_utils.types.encrypted.encrypted_type import AesEngine

# Field-level encryption
class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    username = Column(String(50))
    # Sensitive fields are automatically encrypted
    ssn = Column(EncryptedType(String, secret_key, AesEngine, 'pkcs5'))
    credit_card = Column(EncryptedType(String, secret_key, AesEngine, 'pkcs5'))

# Custom encryption for specific use cases
class EncryptedProfile(Base):
    __tablename__ = 'encrypted_profiles'
    id = Column(Integer, primary_key=True)
    _encrypted_data = Column('encrypted_data', Text)
    
    @property
    def personal_info(self):
        cipher = Fernet(encryption_key)
        return json.loads(cipher.decrypt(self._encrypted_data.encode()).decode())
    
    @personal_info.setter
    def personal_info(self, data):
        cipher = Fernet(encryption_key)
        encrypted = cipher.encrypt(json.dumps(data).encode())
        self._encrypted_data = encrypted.decode()

# Usage
user = User(
    username="john_doe",
    ssn="123-45-6789",  # Automatically encrypted in database
    credit_card="4111-1111-1111-1111"  # Automatically encrypted
)
```
**What it does**: Automatically encrypts sensitive data before storing in database.
**Why use it**: Protects sensitive data even if database is compromised - required for PCI compliance, HIPAA, etc.

### **Dynamic filtering (build queries from user input)**
```python
from typing import Dict, Any, List

def build_dynamic_query(model, filters: Dict[str, Any], db: Session):
    query = db.query(model)
    
    for field, value in filters.items():
        if hasattr(model, field):
            column = getattr(model, field)
            
            if isinstance(value, dict):
                # Handle operators like {"gt": 18, "lt": 65}
                for operator, op_value in value.items():
                    if operator == 'gt':
                        query = query.filter(column > op_value)
                    elif operator == 'lt':
                        query = query.filter(column < op_value)
                    elif operator == 'like':
                        query = query.filter(column.like(f"%{op_value}%"))
                    elif operator == 'in':
                        query = query.filter(column.in_(op_value))
            else:
                query = query.filter(column == value)
    
    return query

# Advanced filtering with search parameters
class SearchParams(BaseModel):
    filters: Dict[str, Any] = {}
    sort_by: Optional[str] = None
    sort_order: str = "asc"
    page: int = 1
    page_size: int = 20

@app.post("/users/search")
def search_users(params: SearchParams, db: Session = Depends(get_db)):
    query = build_dynamic_query(User, params.filters, db)
    
    # Apply sorting
    if params.sort_by and hasattr(User, params.sort_by):
        sort_column = getattr(User, params.sort_by)
        if params.sort_order == "desc":
            query = query.order_by(sort_column.desc())
        else:
            query = query.order_by(sort_column)
    
    # Apply pagination
    offset = (params.page - 1) * params.page_size
    users = query.offset(offset).limit(params.page_size).all()
    total = query.count()
    
    return {
        "users": users,
        "total": total,
        "page": params.page,
        "pages": (total + params.page_size - 1) // params.page_size
    }

# Example usage:
# POST /users/search
# {
#   "filters": {
#     "age": {"gt": 18, "lt": 65},
#     "department": {"in": ["Engineering", "Marketing"]},
#     "name": {"like": "john"}
#   },
#   "sort_by": "created_at",
#   "sort_order": "desc",
#   "page": 1,
#   "page_size": 10
# }
```
**What it does**: Builds database queries dynamically based on user-provided search criteria.
**Why use it**: Powers advanced search interfaces, admin panels, and reporting tools without hardcoding every possible query.

### **GraphQL integration with Strawberry/FastAPI-GraphQL + SQLAlchemy**
```python
import strawberry
from strawberry.fastapi import GraphQLRouter
from typing import List

@strawberry.type
class User:
    id: int
    username: str
    email: str
    posts: List['Post']

@strawberry.type  
class Post:
    id: int
    title: str
    content: str
    author: User

def get_user_from_db(user_id: int) -> User:
    db = SessionLocal()
    db_user = db.query(UserModel).options(joinedload(UserModel.posts)).filter(UserModel.id == user_id).first()
    db.close()
    return User(
        id=db_user.id,
        username=db_user.username,
        email=db_user.email,
        posts=[Post(id=p.id, title=p.title, content=p.content, author=db_user) for p in db_user.posts]
    )

@strawberry.type
class Query:
    @strawberry.field
    def user(self, id: int) -> User:
        return get_user_from_db(id)
    
    @strawberry.field
    def users(self) -> List[User]:
        db = SessionLocal()
        db_users = db.query(UserModel).all()
        db.close()
        return [User(id=u.id, username=u.username, email=u.email, posts=[]) for u in db_users]

schema = strawberry.Schema(query=Query)
graphql_app = GraphQLRouter(schema)

app.include_router(graphql_app, prefix="/graphql")
```
**What it does**: Provides GraphQL API that automatically resolves SQLAlchemy relationships.
**Why use it**: Clients can request exactly the data they need, reducing over-fetching and API complexity.

### **Background tasks with FastAPI workers + DB**
```python
from fastapi import BackgroundTasks
import asyncio

def send_email_notification(user_email: str, message: str):
    # Simulate email sending
    db = SessionLocal()
    try:
        # Log notification
        notification = Notification(
            email=user_email,
            message=message,
            sent_at=datetime.utcnow(),
            status="sent"
        )
        db.add(notification)
        db.commit()
    finally:
        db.close()

def process_large_dataset(dataset_id: int):
    db = SessionLocal()
    try:
        dataset = db.query(Dataset).filter(Dataset.id == dataset_id).first()
        dataset.status = "processing"
        db.commit()
        
        # Simulate processing
        time.sleep(10)
        
        dataset.status = "completed"
        dataset.processed_at = datetime.utcnow()
        db.commit()
    except Exception as e:
        dataset.status = "failed"
        dataset.error_message = str(e)
        db.commit()
    finally:
        db.close()

@app.post("/users/")
def create_user(user: UserCreate, background_tasks: BackgroundTasks, db: Session = Depends(get_db)):
    db_user = User(**user.dict())
    db.add(db_user)
    db.commit()
    
    # Send welcome email in background
    background_tasks.add_task(send_email_notification, user.email, "Welcome!")
    
    return db_user

@app.post("/datasets/{dataset_id}/process")
def process_dataset(dataset_id: int, background_tasks: BackgroundTasks):
    background_tasks.add_task(process_large_dataset, dataset_id)
    return {"message": "Processing started"}
```
**What it does**: Runs time-consuming database operations in background without blocking API responses.
**Why use it**: Improves user experience by handling heavy tasks asynchronously while updating database status.

---

## 13. 🔹 Testing Features

### **SQLite in-memory DB for tests**
```python
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

# Test database setup
SQLALCHEMY_DATABASE_URL = "sqlite:///:memory:"
test_engine = create_engine(SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False})
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=test_engine)

@pytest.fixture
def test_db():
    # Create all tables
    Base.metadata.create_all(bind=test_engine)
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()
        # Clean up
        Base.metadata.drop_all(bind=test_engine)

# Test example
def test_create_user(test_db):
    user = User(username="testuser", email="test@example.com")
    test_db.add(user)
    test_db.commit()
    
    retrieved_user = test_db.query(User).filter(User.username == "testuser").first()
    assert retrieved_user is not None
    assert retrieved_user.email == "test@example.com"
```
**What it does**: Creates a temporary, in-memory database for each test.
**Why use it**: Tests run extremely fast, no cleanup needed, and no interference between tests.

### **Transactional rollback per test**
```python
@pytest.fixture
def transactional_db():
    connection = test_engine.connect()
    transaction = connection.begin()
    session = TestingSessionLocal(bind=connection)
    
    yield session
    
    session.close()
    transaction.rollback()  # Rollback all changes
    connection.close()

def test_user_operations(transactional_db):
    # Create user
    user = User(username="testuser")
    transactional_db.add(user)
    transactional_db.commit()
    
    # Modify user
    user.email = "updated@example.com"
    transactional_db.commit()
    
    # All changes will be rolled back automatically
```
**What it does**: Wraps each test in a transaction that gets rolled back, leaving database clean.
**Why use it**: Faster than recreating database, ensures tests don't affect each other.

### **Fixture-based session management with `pytest`**
```python
@pytest.fixture(scope="function")
def db_session():
    """Provide a database session for a test."""
    session = TestingSessionLocal()
    try:
        yield session
    finally:
        session.close()

@pytest.fixture(scope="function")
def sample_user(db_session):
    """Create a sample user for testing."""
    user = User(username="sampleuser", email="sample@example.com")
    db_session.add(user)
    db_session.commit()
    db_session.refresh(user)
    return user

def test_user_posts(db_session, sample_user):
    post = Post(title="Test Post", content="Test content", user_id=sample_user.id)
    db_session.add(post)
    db_session.commit()
    
    posts = db_session.query(Post).filter(Post.user_id == sample_user.id).all()
    assert len(posts) == 1
    assert posts[0].title == "Test Post"
```
**What it does**: Provides reusable database sessions and test data through pytest fixtures.
**Why use it**: Reduces test code duplication and makes tests more maintainable.

### **Dependency overrides (`app.dependency_overrides[get_db] = override_get_db`)**
```python
from fastapi.testclient import TestClient

def override_get_db():
    try:
        db = TestingSessionLocal()
        yield db
    finally:
        db.close()

# Override the dependency for testing
app.dependency_overrides[get_db] = override_get_db

client = TestClient(app)

def test_create_user_endpoint():
    response = client.post(
        "/users/",
        json={"username": "testuser", "email": "test@example.com"}
    )
    assert response.status_code == 200
    data = response.json()
    assert data["username"] == "testuser"

def test_get_user_endpoint():
    # Create user first
    client.post("/users/", json={"username": "testuser", "email": "test@example.com"})
    
    # Get user
    response = client.get("/users/1")
    assert response.status_code == 200
    data = response.json()
    assert data["username"] == "testuser"

# Clean up
def teardown_module():
    app.dependency_overrides.clear()
```
**What it does**: Replaces production database with test database for API endpoint testing.
**Why use it**: Allows testing complete API endpoints with database operations using test data.

---

## 14. 🔹 Security Features

### **Role-based access control (RBAC) with database-backed roles**
```python
class Role(Base):
    __tablename__ = 'roles'
    id = Column(Integer, primary_key=True)
    name = Column(String(50), unique=True)
    permissions = relationship("Permission", secondary="role_permissions")

class Permission(Base):
    __tablename__ = 'permissions'
    id = Column(Integer, primary_key=True)
    name = Column(String(50), unique=True)
    resource = Column(String(50))  # e.g., 'users', 'posts', 'admin'
    action = Column(String(50))    # e.g., 'create', 'read', 'update', 'delete'

class RolePermission(Base):
    __tablename__ = 'role_permissions'
    role_id = Column(Integer, ForeignKey('roles.id'), primary_key=True)
    permission_id = Column(Integer, ForeignKey('permissions.id'), primary_key=True)

class UserRole(Base):
    __tablename__ = 'user_roles'
    user_id = Column(Integer, ForeignKey('users.id'), primary_key=True)
    role_id = Column(Integer, ForeignKey('roles.id'), primary_key=True)

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    username = Column(String(50))
    roles = relationship("Role", secondary="user_roles")

# Permission checking
def has_permission(user: User, resource: str, action: str, db: Session) -> bool:
    return db.query(Permission).join(RolePermission).join(Role).join(UserRole).filter(
        UserRole.user_id == user.id,
        Permission.resource == resource,
        Permission.action == action
    ).first() is not None

# Decorator for endpoint protection
def require_permission(resource: str, action: str):
    def decorator(func):
        def wrapper(*args, **kwargs):
            current_user = kwargs.get('current_user')
            db = kwargs.get('db')
            
            if not has_permission(current_user, resource, action, db):
                raise HTTPException(status_code=403, detail="Insufficient permissions")
            
            return func(*args, **kwargs)
        return wrapper
    return decorator

# Usage in endpoints
@app.delete("/users/{user_id}")
@require_permission("users", "delete")
def delete_user(user_id: int, current_user: User = Depends(get_current_user), db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    db.delete(user)
    db.commit()
    return {"message": "User deleted"}
```
**What it does**: Creates a flexible permission system where users have roles, and roles have specific permissions for resources and actions.
**Why use it**: Provides fine-grained access control that can be managed through database instead of hardcoding permissions in code.

### **Ownership checks in queries**
```python
def get_user_posts(current_user: User, db: Session):
    # Users can only see their own posts
    return db.query(Post).filter(Post.user_id == current_user.id).all()

def update_post(post_id: int, post_update: PostUpdate, current_user: User, db: Session):
    post = db.query(Post).filter(
        Post.id == post_id,
        Post.user_id == current_user.id  # Ownership check
    ).first()
    
    if not post:
        raise HTTPException(status_code=404, detail="Post not found or access denied")
    
    for field, value in post_update.dict(exclude_unset=True).items():
        setattr(post, field, value)
    
    db.commit()
    return post

# Generic ownership mixin
class OwnedResource:
    @classmethod
    def get_owned_by_user(cls, user_id: int, db: Session):
        return db.query(cls).filter(cls.user_id == user_id)
    
    @classmethod
    def get_owned_resource(cls, resource_id: int, user_id: int, db: Session):
        return db.query(cls).filter(
            cls.id == resource_id,
            cls.user_id == user_id
        ).first()

class Post(Base, OwnedResource):
    __tablename__ = 'posts'
    id = Column(Integer, primary_key=True)
    title = Column(String(255))
    user_id = Column(Integer, ForeignKey('users.id'))

# Usage
@app.get("/my-posts")
def get_my_posts(current_user: User = Depends(get_current_user), db: Session = Depends(get_db)):
    return Post.get_owned_by_user(current_user.id, db).all()
```
**What it does**: Ensures users can only access and modify resources they own.
**Why use it**: Prevents data breaches where users access other users' private data.

### **Preventing SQL injection (SQLAlchemy's ORM prevents raw injection)**
```python
# Safe: Using ORM parameters
def get_user_safe(username: str, db: Session):
    return db.query(User).filter(User.username == username).first()

# Safe: Using bound parameters
def get_users_by_age_safe(min_age: int, db: Session):
    return db.query(User).filter(User.age >= min_age).all()

# Safe: Even with dynamic queries
def search_users_safe(search_term: str, db: Session):
    return db.query(User).filter(User.username.like(f"%{search_term}%")).all()

# Dangerous: Raw SQL (avoid unless necessary)
def get_user_dangerous(username: str, db: Session):
    # DON'T DO THIS - vulnerable to SQL injection
    result = db.execute(f"SELECT * FROM users WHERE username = '{username}'")
    return result.fetchall()

# Safe raw SQL: Using bound parameters
def get_user_raw_safe(username: str, db: Session):
    result = db.execute(
        text("SELECT * FROM users WHERE username = :username"),
        {"username": username}
    )
    return result.fetchall()

# Safe dynamic filtering
def build_safe_filter(filters: dict, db: Session):
    query = db.query(User)
    
    for field, value in filters.items():
        # Validate field exists on model
        if not hasattr(User, field):
            continue
        
        column = getattr(User, field)
        query = query.filter(column == value)  # SQLAlchemy handles escaping
    
    return query.all()
```
**What it does**: SQLAlchemy automatically escapes and parameterizes queries to prevent SQL injection attacks.
**Why use it**: SQL injection is one of the most common attack vectors - ORM protection is automatic and reliable.

### **Field-level masking (custom hybrid properties)**
```python
import re

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    email = Column(String(100))
    phone = Column(String(20))
    ssn = Column(String(11))
    
    @hybrid_property
    def masked_email(self):
        """Show only first 2 chars and domain"""
        if not self.email:
            return None
        username, domain = self.email.split('@')
        return f"{username[:2]}***@{domain}"
    
    @hybrid_property
    def masked_phone(self):
        """Show only last 4 digits"""
        if not self.phone:
            return None
        return f"***-***-{self.phone[-4:]}"
    
    @hybrid_property
    def masked_ssn(self):
        """Show only last 4 digits"""
        if not self.ssn:
            return None
        return f"***-**-{self.ssn[-4:]}"

# Different masking levels based on user role
class UserResponse(BaseModel):
    id: int
    username: str
    email: Optional[str] = None
    masked_email: Optional[str] = None
    phone: Optional[str] = None
    masked_phone: Optional[str] = None

def get_user_response(user: User, current_user: User, is_admin: bool = False):
    if is_admin or user.id == current_user.id:
        # Full access for admin or own profile
        return UserResponse(
            id=user.id,
            username=user.username,
            email=user.email,
            phone=user.phone
        )
    else:
        # Masked data for other users
        return UserResponse(
            id=user.id,
            username=user.username,
            masked_email=user.masked_email,
            masked_phone=user.masked_phone
        )

@app.get("/users/{user_id}")
def get_user(user_id: int, current_user: User = Depends(get_current_user), db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    is_admin = has_permission(current_user, "users", "admin", db)
    return get_user_response(user, current_user, is_admin)
```
**What it does**: Automatically masks sensitive data based on user permissions and context.
**Why use it**: Protects PII while still allowing legitimate business operations, helps with privacy compliance.

### **Query filters per user/tenant**
```python
# Global query filters
class TenantAwareModel:
    tenant_id = Column(Integer, ForeignKey('tenants.id'), nullable=False)
    
    @classmethod
    def for_tenant(cls, tenant_id: int):
        """Return query filtered for specific tenant"""
        return session.query(cls).filter(cls.tenant_id == tenant_id)

class User(Base, TenantAwareModel):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    username = Column(String(50))

class Post(Base, TenantAwareModel):
    __tablename__ = 'posts'
    id = Column(Integer, primary_key=True)
    title = Column(String(255))
    user_id = Column(Integer, ForeignKey('users.id'))

# Automatic tenant filtering middleware
class TenantFilter:
    def __init__(self, tenant_id: int):
        self.tenant_id = tenant_id
    
    def apply_filter(self, query, model):
        if hasattr(model, 'tenant_id'):
            return query.filter(model.tenant_id == self.tenant_id)
        return query

# Dependency for tenant extraction
def get_current_tenant(request: Request, current_user: User = Depends(get_current_user)) -> int:
    # Extract tenant from JWT token, subdomain, or user profile
    tenant_id = getattr(current_user, 'tenant_id', None)
    if not tenant_id:
        raise HTTPException(status_code=403, detail="No tenant access")
    return tenant_id

# Tenant-aware database session
def get_tenant_db(tenant_id: int = Depends(get_current_tenant)):
    db = SessionLocal()
    try:
        # Set tenant context for session
        db.tenant_id = tenant_id
        yield db
    finally:
        db.close()

# Automatic filtering in queries
@app.get("/users/")
def get_users(tenant_id: int = Depends(get_current_tenant), db: Session = Depends(get_db)):
    return User.for_tenant(tenant_id).all()

@app.get("/posts/")
def get_posts(tenant_id: int = Depends(get_current_tenant), db: Session = Depends(get_db)):
    return Post.for_tenant(tenant_id).all()

# Event listener for automatic tenant assignment
@event.listens_for(Session, 'before_insert')
def set_tenant_on_insert(mapper, connection, target):
    # Automatically set tenant_id on new records
    if hasattr(target, 'tenant_id') and not target.tenant_id:
        # Get tenant from current session context
        session = Session.object_session(target)
        if hasattr(session, 'tenant_id'):
            target.tenant_id = session.tenant_id
```
**What it does**: Automatically filters all database queries to only return data for the current user's tenant/organization.
**Why use it**: Essential for multi-tenant SaaS applications to prevent data leakage between customers.

---

## Summary: Why Use FastAPI with SQLAlchemy?

This combination provides a comprehensive, production-ready foundation that scales from simple CRUD applications to complex enterprise systems. Here's what makes it powerful:

### **🚀 Developer Productivity**
- **Type Safety**: Full IDE support with autocompletion and error detection
- **Automatic Documentation**: API docs generated from code
- **Hot Reload**: Instant feedback during development
- **Intuitive APIs**: Python-native interface for both web and database operations

### **⚡ Performance & Scalability**
- **Async Support**: Handle thousands of concurrent requests
- **Connection Pooling**: Efficient database resource utilization
- **Query Optimization**: Automatic and manual performance tuning
- **Caching Integration**: Built-in support for Redis, Memcached

### **🏢 Enterprise Ready**
- **Security**: Built-in protection against common vulnerabilities
- **Compliance**: Audit logging, data encryption, access controls
- **Multi-tenancy**: Scalable architecture for SaaS applications
- **Monitoring**: Integration with observability tools

### **🔧 Maintenance & Testing**
- **Database Migrations**: Version-controlled schema changes
- **Comprehensive Testing**: Unit, integration, and API testing support
- **Error Handling**: Graceful degradation and detailed error reporting
- **Documentation**: Self-documenting code with automatic API specs

### **🌐 Ecosystem Integration**
- **Multiple Databases**: PostgreSQL, MySQL, SQLite, Oracle, SQL Server
- **Authentication**: OAuth, JWT, session-based auth
- **Background Tasks**: Celery, RQ, built-in FastAPI background tasks  
- **Modern Features**: GraphQL, WebSockets, Server-Sent Events

The FastAPI + SQLAlchemy combination essentially provides everything needed to build modern, scalable web applications with minimal boilerplate while maintaining maximum flexibility for complex requirements.

---

## Additional PostgreSQL-Specific Features

### **🔹 Advanced PostgreSQL Data Types**

#### **UPSERT support with `ON CONFLICT DO UPDATE`**
```python
from sqlalchemy.dialects.postgresql import insert

def upsert_user(user_data: dict, db: Session):
    stmt = insert(User).values(**user_data)
    stmt = stmt.on_conflict_do_update(
        index_elements=['email'],
        set_=dict(
            username=stmt.excluded.username,
            updated_at=func.now()
        )
    )
    result = db.execute(stmt)
    db.commit()
    return result

# Bulk upsert
def bulk_upsert_users(users_data: List[dict], db: Session):
    stmt = insert(User).values(users_data)
    stmt = stmt.on_conflict_do_update(
        index_elements=['email'],
        set_={c.name: c for c in stmt.excluded if c.name not in ['id', 'created_at']}
    )
    db.execute(stmt)
    db.commit()
```
**What it does**: Inserts records or updates them if they already exist (based on conflict columns).
**Why use it**: Handles duplicate data gracefully, essential for data imports and synchronization.

#### **RETURNING clauses for insert/update results**
```python
def create_user_with_return(user_data: dict, db: Session):
    stmt = insert(User).values(**user_data).returning(User.id, User.created_at)
    result = db.execute(stmt)
    db.commit()
    return result.first()

def update_user_with_return(user_id: int, updates: dict, db: Session):
    stmt = update(User).where(User.id == user_id).values(**updates).returning(User)
    result = db.execute(stmt)
    db.commit()
    return result.first()
```
**What it does**: Returns specified columns from inserted/updated records without additional queries.
**Why use it**: Reduces database round trips and provides immediate access to generated values.

#### **Row-level locking with `FOR UPDATE`**
```python
def transfer_money_with_lock(from_id: int, to_id: int, amount: Decimal, db: Session):
    # Lock accounts to prevent concurrent modifications
    from_account = db.query(Account).filter(Account.id == from_id).with_for_update().first()
    to_account = db.query(Account).filter(Account.id == to_id).with_for_update().first()
    
    if from_account.balance < amount:
        raise InsufficientFunds()
    
    from_account.balance -= amount
    to_account.balance += amount
    db.commit()

# Different lock modes
def get_locked_record(record_id: int, db: Session):
    # FOR UPDATE NOWAIT - fail immediately if locked
    record = db.query(User).filter(User.id == record_id).with_for_update(nowait=True).first()
    
    # FOR SHARE - allow concurrent reads but block writes
    record = db.query(User).filter(User.id == record_id).with_for_update(read=True).first()
```
**What it does**: Locks specific rows to prevent concurrent modifications during critical operations.
**Why use it**: Ensures data consistency in high-concurrency scenarios like financial transactions.

#### **Optimistic concurrency with version columns**
```python
class Document(Base):
    __tablename__ = 'documents'
    id = Column(Integer, primary_key=True)
    title = Column(String(255))
    content = Column(Text)
    version = Column(Integer, default=1)
    updated_at = Column(DateTime, default=datetime.utcnow)

def update_document_optimistic(doc_id: int, updates: dict, expected_version: int, db: Session):
    result = db.query(Document).filter(
        Document.id == doc_id,
        Document.version == expected_version
    ).update({
        **updates,
        'version': Document.version + 1,
        'updated_at': datetime.utcnow()
    })
    
    if result == 0:
        raise ConcurrentModificationError("Document was modified by another user")
    
    db.commit()
    return db.query(Document).filter(Document.id == doc_id).first()
```
**What it does**: Detects and prevents concurrent modifications using version numbers.
**Why use it**: Alternative to locking that allows concurrent reads and detects conflicts.

### **🔹 Advanced PostgreSQL Indexes**

#### **Specialized Index Types (B-Tree, GIN, GiST, BRIN)**
```python
from sqlalchemy import Index

class Article(Base):
    __tablename__ = 'articles'
    id = Column(Integer, primary_key=True)
    title = Column(String(255))
    content = Column(Text)
    tags = Column(ARRAY(String))
    metadata = Column(JSONB)
    created_at = Column(DateTime)
    
    # Different index types
    __table_args__ = (
        Index('ix_article_title_btree', 'title'),  # Default B-Tree
        Index('ix_article_tags_gin', 'tags', postgresql_using='gin'),  # GIN for arrays
        Index('ix_article_metadata_gin', 'metadata', postgresql_using='gin'),  # GIN for JSONB
        Index('ix_article_created_brin', 'created_at', postgresql_using='brin'),  # BRIN for time series
    )

# Usage with different index types
def search_by_tags(tags: List[str], db: Session):
    # Uses GIN index for fast array operations
    return db.query(Article).filter(Article.tags.overlap(tags)).all()

def search_metadata(key: str, value: str, db: Session):
    # Uses GIN index for JSONB queries
    return db.query(Article).filter(Article.metadata[key].astext == value).all()
```
**What it does**: Creates specialized indexes optimized for different data types and query patterns.
**Why use it**: Dramatically improves query performance for complex data types like arrays and JSON.

#### **Partial indexes with conditions**
```python
class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    email = Column(String(100))
    is_active = Column(Boolean, default=True)
    
    __table_args__ = (
        # Only index active users
        Index('ix_active_users_email', 'email', postgresql_where=text('is_active = true')),
        # Index for recent records only
        Index('ix_recent_users', 'created_at', postgresql_where=text('created_at > NOW() - INTERVAL \'30 days\'')),
    )

def find_active_user_by_email(email: str, db: Session):
    # Uses partial index automatically
    return db.query(User).filter(User.email == email, User.is_active == True).first()
```
**What it does**: Creates indexes that only include rows matching specific conditions.
**Why use it**: Reduces index size and improves performance when you frequently query subsets of data.

### **🔹 Advanced PostgreSQL Data Types**

#### **HSTORE key/value storage**
```python
from sqlalchemy.dialects.postgresql import HSTORE

class Product(Base):
    __tablename__ = 'products'
    id = Column(Integer, primary_key=True)
    name = Column(String(255))
    attributes = Column(HSTORE)  # Key-value pairs

# Usage
def create_product_with_attributes(name: str, attrs: dict, db: Session):
    product = Product(name=name, attributes=attrs)
    db.add(product)
    db.commit()
    return product

def find_products_by_attribute(key: str, value: str, db: Session):
    return db.query(Product).filter(Product.attributes[key] == value).all()

def find_products_with_key(key: str, db: Session):
    return db.query(Product).filter(Product.attributes.has_key(key)).all()
```
**What it does**: Stores key-value pairs within a single column with indexing support.
**Why use it**: Flexible schema for attributes that vary between records, with better performance than JSON for simple key-value queries.

#### **Network Address Types (INET, CIDR, MACADDR)**
```python
from sqlalchemy.dialects.postgresql import INET, CIDR, MACADDR

class NetworkDevice(Base):
    __tablename__ = 'network_devices'
    id = Column(Integer, primary_key=True)
    ip_address = Column(INET)
    network_range = Column(CIDR) 
    mac_address = Column(MACADDR)

def find_devices_in_network(network: str, db: Session):
    return db.query(NetworkDevice).filter(
        NetworkDevice.ip_address.op('<<')(network)  # IP is in network
    ).all()

def find_devices_by_mac_prefix(prefix: str, db: Session):
    return db.query(NetworkDevice).filter(
        NetworkDevice.mac_address.op('~')(f'^{prefix}')
    ).all()
```
**What it does**: Native support for IP addresses, network ranges, and MAC addresses with specialized operators.
**Why use it**: Proper validation and efficient queries for network-related data.

#### **NUMERIC/DECIMAL with precision**
```python
from sqlalchemy import DECIMAL

class FinancialTransaction(Base):
    __tablename__ = 'transactions'
    id = Column(Integer, primary_key=True)
    amount = Column(DECIMAL(precision=15, scale=2))  # Up to 15 digits, 2 decimal places
    exchange_rate = Column(DECIMAL(precision=20, scale=8))  # High precision for rates
    
def calculate_total_with_precision(transactions: List[FinancialTransaction]):
    return sum(t.amount for t in transactions)  # Maintains precision
```
**What it does**: Stores exact decimal numbers without floating-point precision errors.
**Why use it**: Critical for financial calculations where precision errors are unacceptable.

#### **INTERVAL for durations**
```python
from sqlalchemy.dialects.postgresql import INTERVAL

class Task(Base):
    __tablename__ = 'tasks'
    id = Column(Integer, primary_key=True)
    name = Column(String(255))
    estimated_duration = Column(INTERVAL)
    actual_duration = Column(INTERVAL)

def find_overdue_tasks(db: Session):
    return db.query(Task).filter(
        Task.actual_duration > Task.estimated_duration
    ).all()

def find_tasks_by_duration_range(min_hours: int, max_hours: int, db: Session):
    return db.query(Task).filter(
        Task.estimated_duration.between(
            text(f"INTERVAL '{min_hours} hours'"),
            text(f"INTERVAL '{max_hours} hours'")
        )
    ).all()
```
**What it does**: Stores time durations with built-in arithmetic operations.
**Why use it**: Proper handling of time intervals without manual conversion calculations.

### **🔹 Full-Text Search Enhancements**

#### **Ranking and weighting search results (`ts_rank`)**
```python
class Document(Base):
    __tablename__ = 'documents'
    id = Column(Integer, primary_key=True)
    title = Column(String(255))
    content = Column(Text)
    search_vector = Column(TSVectorType('title', 'content', weights={'title': 'A', 'content': 'B'}))

def search_documents_ranked(query: str, db: Session):
    ts_query = func.plainto_tsquery('english', query)
    
    return db.query(
        Document,
        func.ts_rank(Document.search_vector, ts_query).label('rank')
    ).filter(
        Document.search_vector.op('@@')(ts_query)
    ).order_by(text('rank DESC')).all()

def search_with_headline(query: str, db: Session):
    ts_query = func.plainto_tsquery('english', query)
    
    return db.query(
        Document.id,
        Document.title,
        func.ts_headline('english', Document.content, ts_query).label('highlighted_content')
    ).filter(
        Document.search_vector.op('@@')(ts_query)
    ).all()
```
**What it does**: Ranks search results by relevance and provides highlighted snippets.
**Why use it**: Improves search user experience with relevance scoring and context highlighting.

#### **Trigram similarity search with `pg_trgm`**
```python
# Enable pg_trgm extension in migration
def upgrade():
    op.execute('CREATE EXTENSION IF NOT EXISTS pg_trgm')

def fuzzy_search_users(query: str, threshold: float = 0.3, db: Session):
    return db.query(
        User,
        func.similarity(User.username, query).label('similarity')
    ).filter(
        func.similarity(User.username, query) > threshold
    ).order_by(text('similarity DESC')).all()

def search_with_trigram_index(query: str, db: Session):
    # Uses GIN index with pg_trgm operator class
    return db.query(User).filter(
        User.username.op('%')(query)  # Trigram similarity operator
    ).all()

# Create trigram index
class User(Base):
    __tablename__ = 'users'
    username = Column(String(50))
    
    __table_args__ = (
        Index('ix_username_trgm', 'username', postgresql_using='gin', postgresql_ops={'username': 'gin_trgm_ops'}),
    )
```
**What it does**: Finds similar strings based on trigram (3-character) similarity.
**Why use it**: Handles typos and fuzzy matching better than exact text search.

### **🔹 Advanced PostgreSQL Features**

#### **Custom composite types**
```python
from sqlalchemy import TypeDecorator

# Define composite type in migration
def upgrade():
    op.execute("""
        CREATE TYPE address_type AS (
            street VARCHAR(255),
            city VARCHAR(100),
            state VARCHAR(50),
            zip_code VARCHAR(20)
        )
    """)

class Address(TypeDecorator):
    impl = String
    
    def process_bind_param(self, value, dialect):
        if value is not None:
            return f"({value['street']},{value['city']},{value['state']},{value['zip_code']})"
        return value
    
    def process_result_value(self, value, dialect):
        if value is not None:
            # Parse composite type result
            return dict(zip(['street', 'city', 'state', 'zip_code'], value[1:-1].split(',')))
        return value

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    home_address = Column('home_address', Address)

# Usage
user = User(home_address={
    'street': '123 Main St',
    'city': 'Anytown',
    'state': 'CA',
    'zip_code': '12345'
})
```
**What it does**: Creates custom data types that group related fields together.
**Why use it**: Provides type safety and atomicity for related data that belongs together.

#### **LISTEN/NOTIFY for real-time pub/sub messaging**
```python
import asyncio
import asyncpg

class NotificationService:
    def __init__(self, database_url: str):
        self.database_url = database_url
        self.connection = None
    
    async def connect(self):
        self.connection = await asyncpg.connect(self.database_url)
        
    async def listen(self, channel: str, callback):
        await self.connection.add_listener(channel, callback)
    
    async def notify(self, channel: str, payload: str):
        await self.connection.execute(f"NOTIFY {channel}, $1", payload)

# Usage in FastAPI
notification_service = NotificationService(DATABASE_URL)

@app.on_event("startup")
async def startup_event():
    await notification_service.connect()

# Trigger notifications from database changes
def create_trigger():
    op.execute("""
        CREATE OR REPLACE FUNCTION notify_user_changes()
        RETURNS trigger AS $
        BEGIN
            PERFORM pg_notify('user_changes', 
                json_build_object('action', TG_OP, 'user_id', NEW.id)::text);
            RETURN NEW;
        END;
        $ LANGUAGE plpgsql;
        
        CREATE TRIGGER user_change_trigger
        AFTER INSERT OR UPDATE ON users
        FOR EACH ROW EXECUTE FUNCTION notify_user_changes();
    """)

# WebSocket integration for real-time updates
@app.websocket("/ws/user-updates")
async def websocket_user_updates(websocket: WebSocket):
    await websocket.accept()
    
    async def handle_notification(connection, pid, channel, payload):
        await websocket.send_text(payload)
    
    await notification_service.listen('user_changes', handle_notification)
    
    try:
        while True:
            await asyncio.sleep(1)  # Keep connection alive
    except WebSocketDisconnect:
        pass
```
**What it does**: Enables real-time messaging between database and application without polling.
**Why use it**: Powers real-time features like live notifications, chat systems, and collaborative editing.

#### **TimescaleDB integration for time-series queries**
```python
# TimescaleDB hypertable setup in migration
def upgrade():
    op.execute("CREATE EXTENSION IF NOT EXISTS timescaledb")
    
    op.create_table('sensor_data',
        sa.Column('time', sa.DateTime, primary_key=True),
        sa.Column('sensor_id', sa.Integer),
        sa.Column('temperature', sa.Float),
        sa.Column('humidity', sa.Float)
    )
    
    op.execute("SELECT create_hypertable('sensor_data', 'time')")

class SensorData(Base):
    __tablename__ = 'sensor_data'
    time = Column(DateTime, primary_key=True)
    sensor_id = Column(Integer, primary_key=True)
    temperature = Column(Float)
    humidity = Column(Float)

def get_time_bucket_averages(sensor_id: int, interval: str, start_time: datetime, db: Session):
    return db.execute(text("""
        SELECT time_bucket(:interval, time) AS bucket,
               AVG(temperature) as avg_temp,
               AVG(humidity) as avg_humidity
        FROM sensor_data 
        WHERE sensor_id = :sensor_id 
        AND time >= :start_time
        GROUP BY bucket
        ORDER BY bucket
    """), {
        'interval': interval,
        'sensor_id': sensor_id, 
        'start_time': start_time
    }).fetchall()
```
**What it does**: Optimizes PostgreSQL for time-series data with automatic partitioning and specialized functions.
**Why use it**: Essential for IoT applications, monitoring systems, and analytics with time-based data.

### **🔹 Performance and Monitoring**

#### **Multi-database connections (read/write split)**
```python
class DatabaseManager:
    def __init__(self):
        self.write_engine = create_engine(WRITE_DATABASE_URL, pool_pre_ping=True)
        self.read_engine = create_engine(READ_DATABASE_URL, pool_pre_ping=True)
        
        self.WriteSession = sessionmaker(bind=self.write_engine)
        self.ReadSession = sessionmaker(bind=self.read_engine)
    
    def get_write_session(self):
        return self.WriteSession()
    
    def get_read_session(self):
        return self.ReadSession()

db_manager = DatabaseManager()

def get_write_db():
    db = db_manager.get_write_session()
    try:
        yield db
    finally:
        db.close()

def get_read_db():
    db = db_manager.get_read_session()
    try:
        yield db
    finally:
        db.close()

@app.post("/users/")
def create_user(user: UserCreate, db: Session = Depends(get_write_db)):
    # Write operations use write database
    db_user = User(**user.dict())
    db.add(db_user)
    db.commit()
    return db_user

@app.get("/users/")
def list_users(db: Session = Depends(get_read_db)):
    # Read operations use read replica
    return db.query(User).all()
```
**What it does**: Separates read and write operations across different database instances.
**Why use it**: Improves performance by distributing load and allows horizontal scaling of read operations.

#### **Query performance insights with `pg_stat_statements`**
```python
def get_slow_queries(db: Session, min_duration_ms: int = 1000):
    return db.execute(text("""
        SELECT query,
               calls,
               total_time,
               mean_time,
               rows
        FROM pg_stat_statements
        WHERE mean_time > :min_duration
        ORDER BY mean_time DESC
        LIMIT 20
    """), {'min_duration': min_duration_ms}).fetchall()

def reset_query_stats(db: Session):
    db.execute(text("SELECT pg_stat_statements_reset()"))
    db.commit()

# Query analysis endpoint
@app.get("/admin/slow-queries")
def get_slow_queries_endpoint(
    min_duration: int = 1000,
    current_user: User = Depends(get_admin_user),
    db: Session = Depends(get_db)
):
    return get_slow_queries(db, min_duration)
```
**What it does**: Provides detailed statistics about query performance and execution patterns.
**Why use it**: Essential for identifying performance bottlenecks and optimizing database queries.

### **🔹 Advanced Concurrency**

#### **Native async + concurrency with `asyncio.gather`**
```python
async def get_user_dashboard(user_id: int, db: AsyncSession):
    # Execute multiple queries concurrently
    user_task = db.execute(select(User).where(User.id == user_id))
    posts_task = db.execute(select(Post).where(Post.user_id == user_id).limit(10))
    followers_task = db.execute(select(func.count(Follow.id)).where(Follow.following_id == user_id))
    activity_task = db.execute(
        select(Activity).where(Activity.user_id == user_id)
        .order_by(Activity.created_at.desc()).limit(5)
    )
    
    # Wait for all queries to complete
    user_result, posts_result, followers_result, activity_result = await asyncio.gather(
        user_task, posts_task, followers_task, activity_task
    )
    
    return {
        "user": user_result.scalar_one(),
        "recent_posts": posts_result.scalars().all(),
        "follower_count": followers_result.scalar(),
        "recent_activity": activity_result.scalars().all()
    }

@app.get("/dashboard")
async def dashboard(
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_async_db)
):
    return await get_user_dashboard(current_user.id, db)
```
**What it does**: Executes multiple database queries simultaneously using async/await.
**Why use it**: Reduces response time from sum of query times to maximum single query time.

This comprehensive guide now covers all the advanced PostgreSQL-specific features and ensures complete coverage of the FastAPI + SQLAlchemy + PostgreSQL stack capabilities.

---

## 🔹 FastAPI-Specific Features

### **Middleware Integration with Database**

#### **Database Session Middleware**
```python
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
import time

class DatabaseMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        start_time = time.time()
        
        # Add database session to request state
        request.state.db = SessionLocal()
        
        try:
            response = await call_next(request)
            # Commit transaction if successful
            request.state.db.commit()
            
            # Add performance headers
            process_time = time.time() - start_time
            response.headers["X-Process-Time"] = str(process_time)
            
            return response
        except Exception as e:
            # Rollback on any error
            request.state.db.rollback()
            raise
        finally:
            request.state.db.close()

# Global database access
def get_db_from_request(request: Request):
    return request.state.db

app.add_middleware(DatabaseMiddleware)

@app.get("/users/{user_id}")
async def get_user(user_id: int, request: Request):
    db = get_db_from_request(request)
    return db.query(User).filter(User.id == user_id).first()
```

#### **Tenant Isolation Middleware**
```python
class TenantMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        # Extract tenant from subdomain, header, or JWT
        tenant_id = self.extract_tenant(request)
        request.state.tenant_id = tenant_id
        
        # Set row-level security for PostgreSQL
        if hasattr(request.state, 'db'):
            request.state.db.execute(
                text(f"SET app.current_tenant_id = '{tenant_id}'")
            )
        
        response = await call_next(request)
        return response
    
    def extract_tenant(self, request: Request) -> str:
        # From subdomain
        host = request.headers.get("host", "")
        if "." in host:
            subdomain = host.split(".")[0]
            if subdomain != "www":
                return subdomain
        
        # From header
        return request.headers.get("X-Tenant-ID", "default")

app.add_middleware(TenantMiddleware)
```

#### **Audit Logging Middleware**
```python
class AuditMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        # Capture request details
        request_data = {
            "method": request.method,
            "url": str(request.url),
            "headers": dict(request.headers),
            "timestamp": datetime.utcnow()
        }
        
        if request.method in ["POST", "PUT", "PATCH"]:
            # Capture request body for modification operations
            body = await request.body()
            request_data["body"] = body.decode() if body else None
            
            # Re-create request for next middleware
            request = Request(request.scope, receive=lambda: {"type": "http.request", "body": body})
        
        response = await call_next(request)
        
        # Log to database
        if hasattr(request.state, 'db') and hasattr(request.state, 'current_user'):
            audit_log = AuditLog(
                user_id=request.state.current_user.id,
                action=f"{request.method} {request.url.path}",
                details=request_data,
                status_code=response.status_code,
                timestamp=datetime.utcnow()
            )
            request.state.db.add(audit_log)
        
        return response
```

### **WebSocket Features with Database Integration**

#### **Real-time Data Streaming**
```python
from fastapi import WebSocket, WebSocketDisconnect
from typing import List
import json
import asyncio

class ConnectionManager:
    def __init__(self):
        self.active_connections: List[WebSocket] = []
        self.user_connections: Dict[int, List[WebSocket]] = {}
    
    async def connect(self, websocket: WebSocket, user_id: int = None):
        await websocket.accept()
        self.active_connections.append(websocket)
        
        if user_id:
            if user_id not in self.user_connections:
                self.user_connections[user_id] = []
            self.user_connections[user_id].append(websocket)
    
    def disconnect(self, websocket: WebSocket, user_id: int = None):
        self.active_connections.remove(websocket)
        if user_id and user_id in self.user_connections:
            self.user_connections[user_id].remove(websocket)
    
    async def broadcast(self, message: str):
        for connection in self.active_connections:
            try:
                await connection.send_text(message)
            except:
                await self.disconnect(connection)
    
    async def send_to_user(self, user_id: int, message: str):
        if user_id in self.user_connections:
            for connection in self.user_connections[user_id]:
                try:
                    await connection.send_text(message)
                except:
                    await self.disconnect(connection, user_id)

manager = ConnectionManager()

@app.websocket("/ws/notifications/{user_id}")
async def websocket_notifications(websocket: WebSocket, user_id: int):
    await manager.connect(websocket, user_id)
    try:
        while True:
            # Keep connection alive and listen for client messages
            data = await websocket.receive_text()
            
            # Handle real-time queries
            if data.startswith("subscribe:"):
                query_type = data.split(":")[1]
                await handle_subscription(websocket, user_id, query_type)
    except WebSocketDisconnect:
        manager.disconnect(websocket, user_id)

async def handle_subscription(websocket: WebSocket, user_id: int, query_type: str):
    db = SessionLocal()
    try:
        if query_type == "posts":
            # Stream new posts for user
            last_post_id = 0
            while True:
                new_posts = db.query(Post).filter(
                    Post.user_id == user_id,
                    Post.id > last_post_id
                ).all()
                
                for post in new_posts:
                    await websocket.send_text(json.dumps({
                        "type": "new_post",
                        "data": {
                            "id": post.id,
                            "title": post.title,
                            "created_at": post.created_at.isoformat()
                        }
                    }))
                    last_post_id = post.id
                
                await asyncio.sleep(1)  # Poll every second
    finally:
        db.close()
```

#### **Real-time Database Change Notifications**
```python
import asyncpg
import asyncio

class DatabaseNotificationService:
    def __init__(self, database_url: str):
        self.database_url = database_url
        self.connection = None
    
    async def connect(self):
        self.connection = await asyncpg.connect(self.database_url)
    
    async def listen_for_changes(self):
        await self.connection.add_listener('table_changes', self.handle_notification)
    
    async def handle_notification(self, connection, pid, channel, payload):
        data = json.loads(payload)
        
        # Broadcast to relevant WebSocket connections
        if data['table'] == 'posts':
            await manager.broadcast(json.dumps({
                "type": "post_update",
                "action": data['action'],
                "data": data['data']
            }))
        elif data['table'] == 'users':
            user_id = data['data']['id']
            await manager.send_to_user(user_id, json.dumps({
                "type": "profile_update",
                "data": data['data']
            }))

# Database trigger for real-time notifications
def create_notification_triggers():
    op.execute("""
        CREATE OR REPLACE FUNCTION notify_table_changes()
        RETURNS trigger AS $
        DECLARE
            payload json;
        BEGIN
            payload = json_build_object(
                'table', TG_TABLE_NAME,
                'action', TG_OP,
                'data', row_to_json(NEW)
            );
            
            PERFORM pg_notify('table_changes', payload::text);
            RETURN NEW;
        END;
        $ LANGUAGE plpgsql;
        
        -- Create triggers for specific tables
        CREATE TRIGGER posts_change_trigger
        AFTER INSERT OR UPDATE OR DELETE ON posts
        FOR EACH ROW EXECUTE FUNCTION notify_table_changes();
        
        CREATE TRIGGER users_change_trigger  
        AFTER UPDATE ON users
        FOR EACH ROW EXECUTE FUNCTION notify_table_changes();
    """)

# Start notification service
notification_service = DatabaseNotificationService(DATABASE_URL)

@app.on_event("startup")
async def startup_event():
    await notification_service.connect()
    asyncio.create_task(notification_service.listen_for_changes())
```

### **Query and Path Parameters with Database Integration**

#### **Advanced Query Parameter Handling**
```python
from typing import Optional, List
from fastapi import Query, Path
from enum import Enum

class SortOrder(str, Enum):
    asc = "asc"
    desc = "desc"

class UserStatus(str, Enum):
    active = "active"
    inactive = "inactive"
    suspended = "suspended"

@app.get("/users/")
def get_users(
    # Pagination
    page: int = Query(1, ge=1, description="Page number"),
    size: int = Query(10, ge=1, le=100, description="Page size"),
    
    # Filtering
    status: Optional[UserStatus] = Query(None, description="Filter by user status"),
    min_age: Optional[int] = Query(None, ge=0, le=150, description="Minimum age"),
    max_age: Optional[int] = Query(None, ge=0, le=150, description="Maximum age"),
    search: Optional[str] = Query(None, min_length=2, description="Search in username or email"),
    tags: Optional[List[str]] = Query(None, description="Filter by tags"),
    created_after: Optional[datetime] = Query(None, description="Created after date"),
    
    # Sorting
    sort_by: Optional[str] = Query("created_at", description="Sort field"),
    sort_order: SortOrder = Query(SortOrder.desc, description="Sort order"),
    
    # Include related data
    include_posts: bool = Query(False, description="Include user posts"),
    include_profile: bool = Query(False, description="Include user profile"),
    
    db: Session = Depends(get_db)
):
    # Build dynamic query
    query = db.query(User)
    
    # Apply filters
    if status:
        query = query.filter(User.status == status)
    if min_age:
        query = query.filter(User.age >= min_age)
    if max_age:
        query = query.filter(User.age <= max_age)
    if search:
        query = query.filter(
            or_(
                User.username.ilike(f"%{search}%"),
                User.email.ilike(f"%{search}%")
            )
        )
    if tags:
        query = query.filter(User.tags.overlap(tags))
    if created_after:
        query = query.filter(User.created_at >= created_after)
    
    # Apply eager loading
    if include_posts:
        query = query.options(selectinload(User.posts))
    if include_profile:
        query = query.options(joinedload(User.profile))
    
    # Apply sorting
    if hasattr(User, sort_by):
        sort_column = getattr(User, sort_by)
        if sort_order == SortOrder.desc:
            query = query.order_by(sort_column.desc())
        else:
            query = query.order_by(sort_column)
    
    # Apply pagination
    total = query.count()
    users = query.offset((page - 1) * size).limit(size).all()
    
    return {
        "users": users,
        "pagination": {
            "page": page,
            "size": size,
            "total": total,
            "pages": (total + size - 1) // size
        }
    }

@app.get("/users/{user_id}/posts/{post_id}")
def get_user_post(
    user_id: int = Path(..., ge=1, description="User ID"),
    post_id: int = Path(..., ge=1, description="Post ID"),
    include_comments: bool = Query(False, description="Include post comments"),
    db: Session = Depends(get_db)
):
    query = db.query(Post).filter(
        Post.id == post_id,
        Post.user_id == user_id
    )
    
    if include_comments:
        query = query.options(selectinload(Post.comments))
    
    post = query.first()
    if not post:
        raise HTTPException(status_code=404, detail="Post not found")
    
    return post
```

#### **Body Parameters with Validation**
```python
from pydantic import BaseModel, validator, Field
from typing import Optional, List, Dict, Any

class UserCreate(BaseModel):
    username: str = Field(..., min_length=3, max_length=50, regex=r"^[a-zA-Z0-9_]+$")
    email: EmailStr
    password: str = Field(..., min_length=8)
    age: Optional[int] = Field(None, ge=13, le=120)
    tags: Optional[List[str]] = Field(None, max_items=10)
    profile: Optional[Dict[str, Any]] = None
    
    @validator('password')
    def validate_password(cls, v):
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain uppercase letter')
        if not any(c.islower() for c in v):
            raise ValueError('Password must contain lowercase letter')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain digit')
        return v
    
    @validator('tags')
    def validate_tags(cls, v):
        if v:
            for tag in v:
                if len(tag) < 2 or len(tag) > 20:
                    raise ValueError('Tags must be 2-20 characters')
        return v

class UserUpdate(BaseModel):
    username: Optional[str] = Field(None, min_length=3, max_length=50)
    email: Optional[EmailStr] = None
    age: Optional[int] = Field(None, ge=13, le=120)
    tags: Optional[List[str]] = None
    profile: Optional[Dict[str, Any]] = None
    
    class Config:
        # Only include fields that were explicitly set
        exclude_unset = True

@app.post("/users/", response_model=UserResponse)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    # Check if username/email exists
    existing = db.query(User).filter(
        or_(User.username == user.username, User.email == user.email)
    ).first()
    
    if existing:
        raise HTTPException(status_code=400, detail="Username or email already exists")
    
    # Hash password before storing
    hashed_password = hash_password(user.password)
    
    db_user = User(
        username=user.username,
        email=user.email,
        password_hash=hashed_password,
        age=user.age,
        tags=user.tags,
        profile=user.profile
    )
    
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    
    return db_user

@app.patch("/users/{user_id}")
def update_user(
    user_id: int,
    user_update: UserUpdate,
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
    # Authorization check
    if user_id != current_user.id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Not authorized")
    
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    
    # Update only provided fields
    for field, value in user_update.dict(exclude_unset=True).items():
        setattr(user, field, value)
    
    db.commit()
    return user
```

### **File Upload with Database Integration**

#### **File Upload and Storage**
```python
from fastapi import File, UploadFile, Form
import shutil
import uuid
from pathlib import Path

class FileRecord(Base):
    __tablename__ = 'files'
    id = Column(Integer, primary_key=True)
    filename = Column(String(255))
    original_filename = Column(String(255))
    file_path = Column(String(500))
    file_size = Column(Integer)
    mime_type = Column(String(100))
    uploaded_by = Column(Integer, ForeignKey('users.id'))
    uploaded_at = Column(DateTime, default=datetime.utcnow)

UPLOAD_DIR = Path("uploads")
UPLOAD_DIR.mkdir(exist_ok=True)

@app.post("/upload/")
async def upload_file(
    file: UploadFile = File(...),
    description: Optional[str] = Form(None),
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
    # Validate file type
    allowed_types = ["image/jpeg", "image/png", "application/pdf", "text/plain"]
    if file.content_type not in allowed_types:
        raise HTTPException(status_code=400, detail="File type not allowed")
    
    # Validate file size (5MB max)
    contents = await file.read()
    if len(contents) > 5 * 1024 * 1024:
        raise HTTPException(status_code=400, detail="File too large")
    
    # Generate unique filename
    file_id = str(uuid.uuid4())
    file_extension = Path(file.filename).suffix
    unique_filename = f"{file_id}{file_extension}"
    file_path = UPLOAD_DIR / unique_filename
    
    # Save file
    with open(file_path, "wb") as buffer:
        buffer.write(contents)
    
    # Save to database
    file_record = FileRecord(
        filename=unique_filename,
        original_filename=file.filename,
        file_path=str(file_path),
        file_size=len(contents),
        mime_type=file.content_type,
        uploaded_by=current_user.id
    )
    
    db.add(file_record)
    db.commit()
    db.refresh(file_record)
    
    return {
        "file_id": file_record.id,
        "filename": file_record.filename,
        "size": file_record.file_size
    }

@app.get("/files/{file_id}")
async def download_file(
    file_id: int,
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
    file_record = db.query(FileRecord).filter(FileRecord.id == file_id).first()
    if not file_record:
        raise HTTPException(status_code=404, detail="File not found")
    
    # Check permissions
    if file_record.uploaded_by != current_user.id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Not authorized")
    
    return FileResponse(
        file_record.file_path,
        filename=file_record.original_filename,
        media_type=file_record.mime_type
    )
```

### **Background Tasks with Database**

#### **Advanced Background Task Processing**
```python
from fastapi import BackgroundTasks
from celery import Celery
import redis

# Celery setup for heavy background tasks
celery_app = Celery(
    "tasks",
    broker="redis://localhost:6379/0",
    backend="redis://localhost:6379/0"
)

@celery_app.task
def process_large_dataset(dataset_id: int):
    db = SessionLocal()
    try:
        dataset = db.query(Dataset).filter(Dataset.id == dataset_id).first()
        dataset.status = "processing"
        db.commit()
        
        # Simulate heavy processing
        for i in range(100):
            time.sleep(0.1)  # Simulate work
            dataset.progress = i + 1
            db.commit()
        
        dataset.status = "completed"
        dataset.completed_at = datetime.utcnow()
        db.commit()
        
        # Send notification
        notify_user.delay(dataset.user_id, f"Dataset {dataset.name} processed successfully")
        
    except Exception as e:
        dataset.status = "failed"
        dataset.error_message = str(e)
        db.commit()
    finally:
        db.close()

@celery_app.task
def notify_user(user_id: int, message: str):
    db = SessionLocal()
    try:
        notification = Notification(
            user_id=user_id,
            message=message,
            created_at=datetime.utcnow()
        )
        db.add(notification)
        db.commit()
        
        # Send to WebSocket if connected
        asyncio.run(manager.send_to_user(user_id, json.dumps({
            "type": "notification",
            "message": message
        })))
    finally:
        db.close()

# FastAPI background tasks for lighter work
def send_welcome_email(user_email: str):
    db = SessionLocal()
    try:
        # Log email sending
        email_log = EmailLog(
            recipient=user_email,
            subject="Welcome!",
            sent_at=datetime.utcnow(),
            status="sent"
        )
        db.add(email_log)
        db.commit()
    finally:
        db.close()

@app.post("/users/")
def create_user(
    user: UserCreate,
    background_tasks: BackgroundTasks,
    db: Session = Depends(get_db)
):
    db_user = User(**user.dict())
    db.add(db_user)
    db.commit()
    
    # Light background task
    background_tasks.add_task(send_welcome_email, user.email)
    
    return db_user

@app.post("/datasets/{dataset_id}/process")
def process_dataset(
    dataset_id: int,
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
    dataset = db.query(Dataset).filter(
        Dataset.id == dataset_id,
        Dataset.user_id == current_user.id
    ).first()
    
    if not dataset:
        raise HTTPException(status_code=404, detail="Dataset not found")
    
    # Heavy background task with Celery
    process_large_dataset.delay(dataset_id)
    
    return {"message": "Processing started", "dataset_id": dataset_id}
```

### **Response Models and Status Codes**

#### **Advanced Response Handling**
```python
from fastapi.responses import JSONResponse
from fastapi import status

class ErrorDetail(BaseModel):
    error: str
    detail: str
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class SuccessResponse(BaseModel):
    success: bool = True
    message: str
    data: Optional[Any] = None

@app.exception_handler(ValueError)
async def value_error_handler(request: Request, exc: ValueError):
    db = getattr(request.state, 'db', None)
    if db:
        # Log error to database
        error_log = ErrorLog(
            error_type="ValueError",
            message=str(exc),
            url=str(request.url),
            timestamp=datetime.utcnow()
        )
        db.add(error_log)
        db.commit()
    
    return JSONResponse(
        status_code=status.HTTP_400_BAD_REQUEST,
        content=ErrorDetail(
            error="validation_error",
            detail=str(exc)
        ).dict()
    )

@app.post(
    "/users/",
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
    responses={
        201: {"description": "User created successfully"},
        400: {"model": ErrorDetail, "description": "Validation error"},
        409: {"model": ErrorDetail, "description": "User already exists"}
    }
)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    # Check for existing user
    existing = db.query(User).filter(
        or_(User.username == user.username, User.email == user.email)
    ).first()
    
    if existing:
        return JSONResponse(
            status_code=status.HTTP_409_CONFLICT,
            content=ErrorDetail(
                error="user_exists",
                detail="Username or email already exists"
            ).dict()
        )
    
    db_user = User(**user.dict())
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    
    return db_user

@app.get(
    "/users/{user_id}",
    response_model=UserResponse,
    responses={
        200: {"description": "User found"},
        404: {"model": ErrorDetail, "description": "User not found"}
    }
)
def get_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="User not found"
        )
    return user
```

### **Security and Authentication Integration**

#### **JWT Authentication with Database**
```python
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import JWTError, jwt
from passlib.context import CryptContext

security = HTTPBearer()
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"

class TokenData(BaseModel):
    user_id: Optional[int] = None
    scopes: List[str] = []

def create_access_token(user: User, scopes: List[str] = None):
    data = {
        "sub": str(user.id),
        "username": user.username,
        "scopes": scopes or [],
        "exp": datetime.utcnow() + timedelta(hours=24)
    }
    return jwt.encode(data, SECRET_KEY, algorithm=ALGORITHM)

def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
):
    try:
        payload = jwt.decode(credentials.credentials, SECRET_KEY, algorithms=[ALGORITHM])
        user_id = int(payload.get("sub"))
        scopes = payload.get("scopes", [])
        
        if user_id is None:
            raise HTTPException(status_code=401, detail="Invalid token")
        
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")
    
    user = db.query(User).filter(User.id == user_id).first()
    if user is None:
        raise HTTPException(status_code=401, detail="User not found")
    
    # Store scopes in user object for permission checking
    user._scopes = scopes
    return user

@app.post("/auth/login")
def login(credentials: UserLogin, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.username == credentials.username).first()
    
    if not user or not pwd_context.verify(credentials.password, user.password_hash):
        # Log failed attempt
        login_attempt = LoginAttempt(
            username=credentials.username,
            ip_address=request.client.host,
            success=False,
            timestamp=datetime.utcnow()
        )
        db.add(login_attempt)
        db.commit()
        
        raise HTTPException(status_code=401, detail="Invalid credentials")
    
    # Log successful login
    login_attempt = LoginAttempt(
        username=credentials.username,
        user_id=user.id,
        ip_address=request.client.host,
        success=True,
        timestamp=datetime.utcnow()
    )
    db.add(login_attempt)
    
    # Update last login
    user.last_login = datetime.utcnow()
    db.commit()
    
    # Create token with user's permissions
    scopes = [perm.name for role in user.roles for perm in role.permissions]
    token = create_access_token(user, scopes)
    
    return {"access_token": token, "token_type": "bearer"}
```

This update now includes all the essential FastAPI features that integrate with database operations, providing a truly comprehensive guide for building production-ready applications.
