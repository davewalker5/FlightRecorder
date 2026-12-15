FROM mcr.microsoft.com/dotnet/aspnet:11.0 AS runtime
ENV ASPNETCORE_URLS=http://+:80
ARG VERSION
COPY flightrecorder.mvc-${VERSION}.0 /opt/flightrecorder.mvc
WORKDIR /opt/flightrecorder.mvc/bin
ENTRYPOINT [ "./FlightRecorder.Mvc" ]
