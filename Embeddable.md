```java

@Embeddable
@Access(AccessType.FIELD)
public class Coordinates {
    @Column(name = "longitude", precision = 9, scale = 6)
    private Double longitude;

    @Column(name = "latitude", precision = 8, scale = 6)
    private Double latitude;

...
}



@Entity
@Table(name = "courier_gps")
public class CourierGPS {
    @Id
    @GeneratedValue
    private Long id;

    @Embedded
    private Coordinates coordinates;
    ...
}


@Entity
@Table(name = "stock_gps")
public class StockGPS {
    @Id
    @GeneratedValue
    private Long id;

    @Column(name = "date")
    @NotNull
    private LocalDate date;

    @Embedded
    private Coordinates coordinates;
}
```