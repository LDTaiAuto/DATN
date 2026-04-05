idf_component_register(
    SRCS "blink_example_main.c"
    INCLUDE_DIRS "."
    REQUIRES esp_event nvs_flash driver
    PRIV_REQUIRES spi_flash
)