# Design
The distribution lock is base on <b>DistributionLock</b> which come from <a href="https://github.com/Andy-Shao/Gear">Gear Projection</a>.

# Example
```java
@Autowired
private RedisConnectionFactory connectFactory;
    
@Test
public void testTryLock() {
    RedisDistributionLock lock = new RedisDistributionLock(connectFactory , "GearEE-Redis:DistributionLock:testTryLock");
    try {
        lock.tryLock();
    } finally {
        lock.unlock();
    }
}
```