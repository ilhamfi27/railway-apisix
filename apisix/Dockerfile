FROM apache/apisix:3.16.0-debian

# Copy custom configuration
COPY conf/config.yaml /usr/local/apisix/conf/config.yaml

EXPOSE 9080 9180 9091

CMD ["apisix", "start", "-c", "/usr/local/apisix/conf/config.yaml"]
