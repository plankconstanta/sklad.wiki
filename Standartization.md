PSR-0 Autoloading Standard (deprecated in favor of PSR-4)

PSR-1 Basic Coding Standard

PSR-2 Coding Style Guide

PSR-3 Logger Interface

PSR-4 Autoloading Standard

PSR-6/16 Cache interface

PSR-7 HTTP message interfaces

PSR-12 Coding Standart

PSR-15. Стандартизирует обработку HTTP-запросов

### Composer
- The composer dump-autoload command updates the autoloader files without installing or updating the dependencies.
- The Next Significant Release operators are useful for projects following semantic versioning:
-- The ∼ operator fixes the minimum version and accepts any version up to the next significan release (without including it), so ∼1.2 is equivalent to >=1.2 <2.0.0, and ∼1.2.3 to >=1.2.3 <1.3.0. 
-- The ˆ operator works in a very similar way, it fixes the minimum version but aims for maximum interoperability (recommended for libraries). ˆ1.2 is equivalent to >=1.2 <2.0.0 and ˆ1.2.3 to >=1.2.3 <2.0.0,
 
• Composer documentation. https://getcomposer.org/doc 
• Semantic versioning. http://semver.org
• PHP Framework Interop Group. http://php-fig.org